# 모듈 2: rabbitmq_auth_backend_http 플러그인 이해

## 학습 목표

- `rabbitmq_auth_backend_http` 플러그인의 동작 원리를 설명할 수 있다
- 4가지 콜백 엔드포인트의 정확한 요청/응답 형식을 이해한다
- Amazon MQ에서 이 플러그인을 활성화하는 방법을 안다

---

## 2.1 비유: 경비원이 경찰서에 전화해서 확인

### 이전 방식 (Internal DB)

```
[이전 방식: 경비원이 자기 수첩을 봄]

방문자 도착
    |
    v
경비원: "잠깐, 내 수첩에서 찾아볼게요."
    |
    | 수첩 (내부 DB) 확인
    v
수첩에 있으면 -> 통과
수첩에 없으면 -> 거절
```

### 새 방식 (HTTP Backend)

```
[새 방식: 경비원이 본부에 전화해서 확인]

방문자 도착
    |
    v
경비원: "잠깐, 본부에 전화해서 확인해볼게요."
    |
    | 전화 (HTTP 요청)
    v
본부 (Auth HTTP Server)
    |
    | "이 사람 맞습니다, 통과시키세요" (allow)
    | "모르는 사람입니다, 거절하세요" (deny)
    v
경비원: 본부의 지시대로 결정
```

**핵심**: RabbitMQ 자체는 판단하지 않습니다. 매번 외부 HTTP 서버에 물어봅니다.
이 덕분에 여러분의 비즈니스 로직이 어떻든 RabbitMQ가 따를 수 있습니다.

---

## 2.2 플러그인 동작 전체 흐름

```
[전체 인증 플로우]

AMQP 클라이언트
    |
    | 1) 연결 시도 (username, password, vhost)
    v
RabbitMQ Broker
    |
    | 2) POST /auth/user
    |    username=alice&password=secret&client_ip=10.0.1.5
    v
Auth HTTP Server (여러분이 만드는 서버)
    |
    | 3) 응답: allow administrator management
    v
RabbitMQ Broker
    |
    | 4) POST /auth/vhost
    |    username=alice&vhost=production&ip=10.0.1.5
    v
Auth HTTP Server
    |
    | 5) 응답: allow
    v
RabbitMQ Broker: 연결 허용!

이후 클라이언트가 queue에 접근할 때마다:
    |
    | 6) POST /auth/resource
    |    username=alice&vhost=production&resource=queue&name=orders&permission=read
    v
Auth HTTP Server
    |
    | 7) 응답: allow
    v
RabbitMQ Broker: 작업 허용!
```

---

## 2.3 4가지 콜백 엔드포인트 상세

### 엔드포인트 1: /auth/user

**언제 호출되나**: 클라이언트가 처음 연결할 때 (AMQP handshake)

**목적**: 사용자 인증 (Authentication) - 이 사용자가 유효한가?

#### 요청 (HTTP POST, form-encoded)

```
POST /auth/user HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=alice&password=s3cr3t&client_ip=203.0.113.5
```

| 파라미터 | 설명 | 예시 |
|----------|------|------|
| `username` | 클라이언트가 제공한 사용자명 | `alice` |
| `password` | 클라이언트가 제공한 비밀번호 (평문!) | `s3cr3t` |
| `client_ip` | 클라이언트의 IP 주소 | `203.0.113.5` |

> **주의**: 비밀번호가 평문으로 전송됩니다. 반드시 TLS(HTTPS)를 사용해야 합니다.

#### 응답 형식

```
# 성공: 사용자 허용, 태그(역할) 포함
allow administrator management

# 성공: 태그 없음
allow

# 실패: 거절
deny

# 실패: (빈 응답도 거절로 처리됨)
```

**태그(Tags) 목록**

| 태그 | 의미 |
|------|------|
| `administrator` | RabbitMQ 관리자 (모든 권한) |
| `monitoring` | 모니터링 읽기 권한 |
| `management` | 관리 UI 접근 가능 |
| `policymaker` | 정책 관리 가능 |
| `impersonator` | 다른 사용자를 대신하여 행동 가능 |

---

### 엔드포인트 2: /auth/vhost

**언제 호출되나**: 사용자가 특정 vhost에 접근하려 할 때

**목적**: vhost 접근 인가 (Authorization) - 이 사용자가 이 vhost에 들어갈 수 있나?

#### 요청 (HTTP POST, form-encoded)

```
POST /auth/vhost HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=alice&vhost=production&ip=203.0.113.5
```

| 파라미터 | 설명 | 예시 |
|----------|------|------|
| `username` | 사용자명 | `alice` |
| `vhost` | 접근하려는 vhost 이름 | `production` |
| `ip` | 클라이언트 IP | `203.0.113.5` |

> **참고**: vhost 이름에 `/`가 있을 경우 URL 인코딩됩니다. `/production` -> `%2Fproduction`

#### 응답 형식

```
# 허용
allow

# 거절
deny
```

#### 실제 활용 예시

```python
# Auth 서버에서 이런 로직을 구현할 수 있음:

def check_vhost(username, vhost, ip):
    # 데이터베이스에서 사용자의 허용 vhost 목록 조회
    allowed_vhosts = db.get_allowed_vhosts(username)
    
    if vhost in allowed_vhosts:
        return "allow"
    else:
        return "deny"
```

---

### 엔드포인트 3: /auth/resource

**언제 호출되나**: 클라이언트가 exchange, queue를 선언/삭제/접근할 때

**목적**: 리소스 접근 인가 - 이 사용자가 이 리소스에 이 작업을 할 수 있나?

#### 요청 (HTTP POST, form-encoded)

```
POST /auth/resource HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=alice&vhost=production&resource=queue&name=orders&permission=read
```

| 파라미터 | 설명 | 가능한 값 |
|----------|------|-----------|
| `username` | 사용자명 | - |
| `vhost` | 현재 vhost | - |
| `resource` | 리소스 종류 | `queue`, `exchange` |
| `name` | 리소스 이름 | `orders`, `amq.direct`, etc. |
| `permission` | 요청하는 권한 | `configure`, `write`, `read` |

**permission 값의 의미**

| 값 | 의미 |
|----|------|
| `configure` | exchange/queue 선언, 삭제, 바인딩 설정 |
| `write` | exchange에 메시지 발행, queue에 메시지 넣기 |
| `read` | queue에서 메시지 소비, queue에서 읽기 |

#### 응답 형식

```
# 허용
allow

# 거절
deny
```

#### 실제 활용 예시 (tenant 격리)

```python
# tenant별 queue 격리 예시
def check_resource(username, vhost, resource, name, permission):
    # 사용자의 tenant_id 조회
    tenant_id = db.get_tenant_id(username)
    
    if resource == "queue":
        # queue 이름이 tenant_id로 시작해야만 허용
        if name.startswith(f"tenant_{tenant_id}_"):
            return "allow"
        # 공용 queue는 read만 허용
        elif name.startswith("shared_") and permission == "read":
            return "allow"
        else:
            return "deny"
    
    return "allow"
```

---

### 엔드포인트 4: /auth/topic

**언제 호출되나**: topic exchange를 통해 메시지를 발행/구독할 때

**목적**: topic 라우팅 키 기반 세밀한 제어

#### 요청 (HTTP POST, form-encoded)

```
POST /auth/topic HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=alice&vhost=production&resource=topic&name=amq.topic&permission=write&routing_key=orders.new
```

| 파라미터 | 설명 | 예시 |
|----------|------|------|
| `username` | 사용자명 | `alice` |
| `vhost` | 현재 vhost | `production` |
| `resource` | 항상 `topic` | `topic` |
| `name` | exchange 이름 | `amq.topic` |
| `permission` | `write` (발행) 또는 `read` (구독) | `write` |
| `routing_key` | 라우팅 키 | `orders.new` |

#### 응답 형식

```
# 허용
allow

# 거절
deny
```

#### 실제 활용 예시 (서비스 간 격리)

```python
# 서비스별 routing_key 네임스페이스 격리
def check_topic(username, vhost, name, permission, routing_key):
    # service 계정은 자신의 서비스명으로 시작하는 routing_key만 발행 가능
    service_name = db.get_service_name(username)
    
    if permission == "write":
        # "orders.*", "orders.new", "orders.complete" 등만 허용
        if routing_key.startswith(f"{service_name}."):
            return "allow"
        return "deny"
    
    # 구독(read)은 더 넓게 허용
    return "allow"
```

---

## 2.4 요청/응답 전체 예시 시나리오

### 시나리오: Python 서비스가 RabbitMQ에 연결하여 메시지를 발행

```
[타임라인]

t=0: Python 서비스가 RabbitMQ에 연결 시도
     username=py-service, password=abc123, vhost=production

t=1: RabbitMQ -> Auth Server
     POST /auth/user
     username=py-service&password=abc123&client_ip=10.0.1.100

t=2: Auth Server -> RabbitMQ
     "allow"

t=3: RabbitMQ -> Auth Server
     POST /auth/vhost
     username=py-service&vhost=production&ip=10.0.1.100

t=4: Auth Server -> RabbitMQ
     "allow"

t=5: 연결 성립!

t=6: Python 서비스가 queue "order_events"에 메시지 발행 시도

t=7: RabbitMQ -> Auth Server
     POST /auth/resource
     username=py-service&vhost=production&resource=queue&name=order_events&permission=write

t=8: Auth Server -> RabbitMQ
     "allow"

t=9: 메시지 발행 성공!
```

---

## 2.5 중요 특성: 매 작업마다 확인

이것이 HTTP backend 플러그인의 가장 중요한 특성입니다.

```
[작업 횟수와 콜백 호출 횟수]

연결 1회:
  /auth/user  -> 1회
  /auth/vhost -> 1회

exchange 선언 1회:
  /auth/resource (configure) -> 1회

queue 선언 3개:
  /auth/resource (configure) -> 3회

메시지 발행 100회:
  /auth/resource (write) -> 100회 !! (매번 확인)

메시지 소비 50회:
  /auth/resource (read) -> 50회
```

> **성능 주의사항**: 메시지 처리량이 높은 환경에서는 Auth Server가 병목이 될 수 있습니다.
> 이를 위해 `rabbitmq_auth_backend_cache` 플러그인과 함께 사용하는 것을 권장합니다.

### 캐시 플러그인 설정 예시

```
# rabbitmq.conf
auth_backends.1 = rabbit_auth_backend_cache
auth_cache.cached_backend = rabbit_auth_backend_http
auth_cache.cache_ttl = 60000  # 60초 캐시

auth_http.http_method = post
auth_http.user_path = https://auth.example.com/auth/user
auth_http.vhost_path = https://auth.example.com/auth/vhost
auth_http.resource_path = https://auth.example.com/auth/resource
auth_http.topic_path = https://auth.example.com/auth/topic
```

---

## 2.6 Amazon MQ에서 플러그인 설정

Amazon MQ for RabbitMQ는 플러그인 설정을 **RabbitMQ 설정 파일**을 통해 합니다.

### 설정 파일 형식 (advanced.config)

Amazon MQ에서는 `rabbitmq.conf` 방식과 `advanced.config` (Erlang 형식) 두 가지를
모두 지원합니다. HTTP auth backend는 보통 `rabbitmq.conf` 형식을 사용합니다.

```ini
# rabbitmq.conf (Amazon MQ 설정 파일에 이 내용을 입력)

# HTTP auth backend 활성화
auth_backends.1 = rabbit_auth_backend_http

# 각 콜백 URL 설정
auth_http.http_method   = post
auth_http.user_path     = https://auth.mycompany.com/auth/user
auth_http.vhost_path    = https://auth.mycompany.com/auth/vhost
auth_http.resource_path = https://auth.mycompany.com/auth/resource
auth_http.topic_path    = https://auth.mycompany.com/auth/topic

# SSL 설정 (선택사항, mTLS 사용 시)
# auth_http.ssl_options.certfile = /path/to/client.crt
# auth_http.ssl_options.keyfile  = /path/to/client.key
# auth_http.ssl_options.cafile   = /path/to/ca.crt
```

### AWS 콘솔에서 설정 적용 방법

1. AWS 콘솔 -> Amazon MQ -> 해당 Broker 선택
2. "Configuration" 탭 클릭
3. "Edit configuration" 클릭
4. 위의 설정 내용 입력
5. "Save" 후 "Apply" -> Broker 재시작 필요

### AWS CLI로 설정 적용

```bash
# 설정 파일 내용을 Base64로 인코딩
CONFIG_DATA=$(base64 -i rabbitmq.conf)

# 새 Configuration 버전 생성
aws mq create-configuration \
  --name "auth-http-config" \
  --engine-type RABBITMQ \
  --engine-version "3.13" \
  --data "$CONFIG_DATA"

# Broker에 Configuration 적용
aws mq update-broker \
  --broker-id "your-broker-id" \
  --configuration "{\"id\": \"your-config-id\", \"revision\": 1}"
```

---

## 2.7 Auth HTTP Server 응답 형식 정리

RabbitMQ 공식 문서 기준 응답 형식을 다시 한번 정확히 정리합니다.

```
[Content-Type]
text/plain 으로 응답해야 함

[/auth/user 응답]
허용:  "allow"  또는  "allow <태그1> <태그2>"
거절:  "deny"

[/auth/vhost 응답]
허용:  "allow"
거절:  "deny"

[/auth/resource 응답]
허용:  "allow"
거절:  "deny"

[/auth/topic 응답]
허용:  "allow"
거절:  "deny"
```

**중요**: HTTP 상태 코드는 항상 200이어야 합니다. 4xx, 5xx 응답은 거절로 처리되지만,
명시적으로 `deny`를 반환하는 것이 더 안전한 방식입니다.

---

## 2.8 보안 고려사항

### 비밀번호 전송 보안

```
[위험한 구성]
RabbitMQ broker -> HTTP (평문) -> Auth Server
                                     |
                                     | 비밀번호가 평문으로 전송됨!
                                     | 네트워크 스니핑에 취약

[안전한 구성]
RabbitMQ broker -> HTTPS (암호화) -> Auth Server
                                         |
                                         | TLS로 암호화된 전송
                                         | 중간자 공격 불가
```

### mTLS 설정 (상호 인증)

```
[mTLS 흐름]

RabbitMQ broker                Auth Server
    |                              |
    | -- 내 인증서 제시 ----------> |
    |    (client cert)             | "RabbitMQ가 맞네요"
    |                              |
    | <-- 서버 인증서 제시 -------- |
    | "진짜 Auth Server가 맞네요"   |
    |                              |
    | ===== 암호화 통신 시작 ===== |
```

### Fail-open vs Fail-closed

```
[Auth Server가 다운된 경우 어떻게 할 것인가?]

Fail-open (안전하지 않음):
  Auth Server 응답 없음 -> 일단 허용
  -> 서비스 중단은 없지만 보안 위험

Fail-closed (권장):
  Auth Server 응답 없음 -> 연결 거부
  -> 서비스 중단은 있지만 보안 유지

RabbitMQ의 기본 동작: Fail-closed
(HTTP 요청 실패 시 -> deny로 처리)
```

---

## 2.9 실습 과제

### 과제 2-1: Auth Server 응답 형식 연습

다음 상황에서 Auth Server가 반환해야 하는 응답을 작성하세요:

1. `admin` 사용자가 올바른 비밀번호로 로그인. `administrator` 태그를 부여해야 함.
2. `service-a` 사용자가 `staging` vhost에 접근 시도. 허용해야 함.
3. `service-b` 사용자가 `queue_tenant_001_orders`에 write 시도.
   `service-b`의 tenant는 `002`. 거절해야 함.
4. `service-c` 사용자가 topic exchange에서 `payments.success` routing key로 발행 시도.
   허용해야 함.

### 과제 2-2: 간단한 Auth Server 구현 (Python)

```python
# simple_auth_server.py
from flask import Flask, request

app = Flask(__name__)

# 허용된 사용자 목록 (실제로는 DB에서 조회)
USERS = {
    "alice": "password123",
    "bob": "securepass",
}

@app.route('/auth/user', methods=['POST'])
def auth_user():
    username = request.form.get('username')
    password = request.form.get('password')
    
    if username in USERS and USERS[username] == password:
        return "allow", 200
    return "deny", 200

@app.route('/auth/vhost', methods=['POST'])
def auth_vhost():
    # 일단 모든 vhost 허용
    return "allow", 200

@app.route('/auth/resource', methods=['POST'])
def auth_resource():
    # 일단 모든 resource 허용
    return "allow", 200

@app.route('/auth/topic', methods=['POST'])
def auth_topic():
    # 일단 모든 topic 허용
    return "allow", 200

if __name__ == '__main__':
    app.run(port=8080)
```

이 서버를 실행하고 `curl`로 각 엔드포인트를 테스트해보세요:

```bash
# user 인증 테스트
curl -X POST http://localhost:8080/auth/user \
  -d "username=alice&password=password123&client_ip=127.0.0.1"
# 예상: allow

curl -X POST http://localhost:8080/auth/user \
  -d "username=alice&password=wrongpass&client_ip=127.0.0.1"
# 예상: deny
```

---

## 2.10 확인 질문

**Q1**: `/auth/user` 엔드포인트가 `allow administrator` 를 반환하면 어떤 의미인가요?

**Q2**: `permission=configure` vs `permission=write` vs `permission=read`의 차이는 무엇인가요?

**Q3**: `/auth/topic` 엔드포인트는 언제 호출되나요?
일반 `direct` exchange를 사용할 때도 호출되나요?

**Q4**: Auth Server에서 HTTP 500 오류가 발생하면 RabbitMQ는 어떻게 처리하나요?

**Q5**: 메시지를 초당 10,000개 처리하는 서비스에서 HTTP auth backend를 사용하면
어떤 문제가 발생할 수 있고, 어떻게 해결할 수 있나요?

---

## 답변 가이드

**A1**: 해당 사용자에게 `administrator` 역할(태그)을 부여합니다.
이 사용자는 RabbitMQ 관리 UI에 접근하고 모든 관리 작업을 수행할 수 있습니다.

**A2**:
- `configure`: exchange/queue를 생성, 삭제, 바인딩하는 관리 작업
- `write`: exchange에 메시지를 발행하거나 queue에 메시지를 넣는 작업
- `read`: queue에서 메시지를 소비(consume)하는 작업

**A3**: `topic` exchange를 사용하는 경우에만 호출됩니다.
`direct`, `fanout`, `headers` exchange 사용 시에는 `/auth/resource`가 호출되고,
`/auth/topic`은 호출되지 않습니다.

**A4**: RabbitMQ는 HTTP 요청 실패(5xx, 타임아웃)를 `deny`로 처리합니다.
즉, Auth Server가 죽으면 모든 연결이 거부됩니다. (Fail-closed)

**A5**: 초당 10,000개 메시지라면 `/auth/resource`가 초당 10,000번 이상 호출됩니다.
이는 Auth Server에 매우 높은 부하를 줍니다. 해결책:
- `rabbitmq_auth_backend_cache` 플러그인으로 결과 캐싱 (가장 권장)
- Auth Server 수평 확장 (여러 인스턴스)
- Cache TTL을 적절히 설정 (너무 길면 권한 변경이 늦게 반영)

---

## 다음 모듈

다음 모듈에서는 Amazon MQ의 네트워크 아키텍처를 이해합니다.
왜 broker가 Internal ALB에 접근할 수 없는지, 그 기술적 이유를 정확히 파악합니다.

[-> 모듈 3: Amazon MQ 네트워크 아키텍처 이해](./03_amazon_mq_network.md)
