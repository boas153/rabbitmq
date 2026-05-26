# 모듈 1: RabbitMQ 인증 기초

## 학습 목표

- RabbitMQ가 클라이언트 연결 시 인증을 어떻게 처리하는지 이해한다
- Internal (built-in) 데이터베이스 방식의 동작 원리를 설명할 수 있다
- 왜 동적/외부 인증이 필요한지 설명할 수 있다

---

## 1.1 비유로 이해하는 RabbitMQ 인증

### 아파트 경비실 비유

RabbitMQ를 대형 아파트 단지라고 생각해봅시다.

```
[아파트 단지 = RabbitMQ Broker]

정문 경비실
    |
    | "입주민 명부 확인"
    v
경비실 서랍 (내부 DB)
    |
    | 명부에 있음 -> 통과
    | 명부에 없음 -> 거절
    v
단지 내부 (vhost, queue, exchange)
```

**현재 상황**: 경비원이 자기 서랍 안에 있는 명부만 보고 판단합니다.
이 명부가 바로 RabbitMQ의 **Internal Database**입니다.

경비원은:
1. "이름이 뭐예요?" -> 사용자명 확인 (Authentication)
2. "몇 동 가세요?" -> vhost 접근 권한 확인 (Authorization)
3. "거기서 뭐 하실 건가요?" -> resource 권한 확인 (Authorization)

---

## 1.2 RabbitMQ 인증의 두 단계

RabbitMQ의 접근 제어는 크게 두 단계로 나뉩니다.

### 단계 1: Authentication (인증) - "당신이 누구인가?"

```
클라이언트 ----[username + password]----> RabbitMQ
                                              |
                                    "이 사람이 등록된 사용자인가?"
                                              |
                                    YES -> 다음 단계
                                    NO  -> Connection Refused
```

### 단계 2: Authorization (인가) - "당신이 무엇을 할 수 있는가?"

```
인증 통과한 클라이언트
        |
        | "vhost /production 에 들어가도 되나요?"
        v
    RabbitMQ
        |
        | "이 사용자의 vhost 권한 확인..."
        v
    YES -> 진입 허용
    NO  -> 접근 거부

        |
        | "queue orders 에 메시지를 넣어도 되나요?"
        v
    RabbitMQ
        |
        | "이 사용자의 resource 권한 확인..."
        v
    YES -> 작업 허용
    NO  -> 작업 거부
```

---

## 1.3 Internal Database 방식 상세

RabbitMQ 기본 인증 방식은 `rabbit_auth_backend_internal`입니다.

### 데이터 저장 위치

RabbitMQ는 사용자 정보를 내부 Mnesia 데이터베이스에 저장합니다.

```
RabbitMQ 내부 구조
┌─────────────────────────────────────┐
│  Mnesia DB (내부 데이터베이스)       │
│  ┌─────────────────────────────┐    │
│  │  Users Table                │    │
│  │  ┌──────────┬────────────┐  │    │
│  │  │ username │ password   │  │    │
│  │  ├──────────┼────────────┤  │    │
│  │  │ alice    │ hash(pw1)  │  │    │
│  │  │ bob      │ hash(pw2)  │  │    │
│  │  │ service1 │ hash(pw3)  │  │    │
│  │  └──────────┴────────────┘  │    │
│  └─────────────────────────────┘    │
│                                     │
│  ┌─────────────────────────────┐    │
│  │  Permissions Table          │    │
│  │  ┌───────┬───────┬────────┐ │    │
│  │  │ user  │ vhost │ perms  │ │    │
│  │  ├───────┼───────┼────────┤ │    │
│  │  │ alice │ /     │ .*,.*,.│ │    │
│  │  │ bob   │ /prod │ .*,.*,.│ │    │
│  │  └───────┴───────┴────────┘ │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

### 사용자 관리 명령어

```bash
# 사용자 추가
rabbitmqctl add_user alice mypassword

# 사용자 태그 설정 (관리자 권한)
rabbitmqctl set_user_tags alice administrator

# vhost 권한 설정
# 형식: rabbitmqctl set_permissions -p <vhost> <user> <configure> <write> <read>
# configure: exchange/queue 선언/삭제 권한 (정규식)
# write: 메시지 발행 권한 (정규식)
# read: 메시지 소비 권한 (정규식)
rabbitmqctl set_permissions -p /production alice ".*" ".*" ".*"

# 사용자 목록 확인
rabbitmqctl list_users

# 권한 목록 확인
rabbitmqctl list_permissions -p /production
```

---

## 1.4 Internal Database 방식의 한계

### 문제 1: 정적(Static) 권한 관리

```
[문제 상황]

서비스가 100개라면?
  - service_001 / password001
  - service_002 / password002
  - ...
  - service_100 / password100

RabbitMQ 관리자가 직접 100개 계정을 관리해야 함.
새 서비스 추가 -> 수동 작업 필요
서비스 삭제 -> 수동 정리 필요
비밀번호 변경 -> 수동 업데이트 필요
```

### 문제 2: 세밀한 동적 권한 제어 불가

```
[실제 필요한 상황]

"사용자 A는 오늘만 queue_order_20260526 에만 접근 가능"
"사용자 B는 tenant_001 prefix가 붙은 queue에만 접근 가능"
"사용자 C의 접근 권한은 외부 DB의 현재 상태에 따라 결정됨"

-> Internal DB의 정규식 패턴만으로는 이런 동적 규칙을 표현할 수 없음
```

### 문제 3: 다른 시스템과 연동 불가

```
[이상적인 구조]

회사 LDAP/AD  ──────┐
외부 권한 DB  ──────┤──> RabbitMQ 인증 결정
Kubernetes SA ──────┘

-> Internal DB는 완전히 독립적이어서 외부 시스템 연동이 없음
```

---

## 1.5 RabbitMQ 인증 백엔드 플러그인 체계

RabbitMQ는 인증 방식을 플러그인으로 교체할 수 있도록 설계되어 있습니다.

```
rabbitmq.conf 설정
┌─────────────────────────────────────────────────────────┐
│  auth_backends.1 = rabbit_auth_backend_internal         │
│  auth_backends.2 = rabbit_auth_backend_http             │
│  auth_backends.3 = rabbit_auth_backend_ldap             │
│  auth_backends.4 = rabbit_auth_backend_oauth2           │
└─────────────────────────────────────────────────────────┘
          |
          | 여러 백엔드를 체인으로 설정 가능
          | (순서대로 시도, 첫 번째 성공 시 통과)
          v
```

### 사용 가능한 백엔드 목록

| 백엔드 | 설명 | 사용 사례 |
|--------|------|-----------|
| `rabbit_auth_backend_internal` | 내장 DB 사용 | 기본값, 소규모 환경 |
| `rabbit_auth_backend_http` | 외부 HTTP 서버에 위임 | 동적 권한, 커스텀 로직 |
| `rabbit_auth_backend_ldap` | LDAP/Active Directory | 기업 환경, 조직 계정 |
| `rabbit_auth_backend_oauth2` | OAuth 2.0 JWT 토큰 | 현대적 서비스, SSO |
| `rabbit_auth_backend_cache` | 캐시 레이어 추가 | 다른 백엔드 앞에 추가하여 성능 향상 |

### 체인 방식 예시

```
# 설정 예시: LDAP 먼저 시도, 실패하면 internal DB 시도
auth_backends.1 = rabbit_auth_backend_ldap
auth_backends.2 = rabbit_auth_backend_internal

# 연결 흐름:
클라이언트 연결 시도
        |
        v
    LDAP 확인
        |
    성공 -> 인증 완료
    실패 -> Internal DB 확인
                |
            성공 -> 인증 완료
            실패 -> 연결 거부
```

---

## 1.6 Amazon MQ에서의 인증 설정

Amazon MQ for RabbitMQ는 설정 방식이 일반 RabbitMQ와 약간 다릅니다.

### Amazon MQ 설정 방식

일반 RabbitMQ의 `rabbitmq.conf` 파일 대신, Amazon MQ는 **RabbitMQ 설정 파일**을
AWS 콘솔이나 API를 통해 관리합니다.

```
[Amazon MQ 설정 구조]

AWS 콘솔 / AWS API
        |
        | configuration 파일 업로드
        v
Amazon MQ Configuration Resource
        |
        | broker에 적용
        v
RabbitMQ Broker (AWS 관리 VPC)
```

### Amazon MQ에서 기본 제공되는 인증

Amazon MQ for RabbitMQ는 기본적으로:
1. **Amazon MQ 사용자** (콘솔에서 생성한 user/password) 를 사용
2. 이 사용자는 내부적으로 RabbitMQ Internal Database에 동기화됨
3. 추가로 `rabbitmq_auth_backend_http` 플러그인 활성화 가능

---

## 1.7 실습 과제

### 과제 1-1: 기본 개념 확인

다음 시나리오를 읽고 어떤 인증 단계(Authentication vs Authorization)에 해당하는지 답하세요:

1. 사용자 `alice`가 비밀번호 `wrongpassword`로 연결을 시도했다 -> ?
2. 사용자 `bob`이 올바른 비밀번호로 연결했지만 vhost `/production`에 접근하려 한다.
   그런데 bob의 권한에는 `/staging`만 있다 -> ?
3. 사용자 `service1`이 `queue_private`에서 메시지를 읽으려 하는데,
   `service1`의 read 권한 패턴이 `^queue_public.*$` 다 -> ?

### 과제 1-2: Docker로 RabbitMQ 실행

```bash
# RabbitMQ 실행 (관리 UI 포함)
docker run -d \
  --name rabbitmq-test \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:3.13-management

# 기본 자격증명: guest / guest
# 관리 UI: http://localhost:15672
```

실행 후 다음을 해보세요:
1. 관리 UI에서 새 사용자 `testuser` / `testpass` 생성
2. vhost `/test` 생성
3. `testuser`에게 `/test` vhost 권한 부여
4. 브라우저에서 `http://localhost:15672/#/users` 접속하여 권한 확인

### 과제 1-3: CLI로 권한 관리 연습

```bash
# 컨테이너 내부로 진입
docker exec -it rabbitmq-test bash

# 사용자 목록 확인
rabbitmqctl list_users

# 새 사용자 생성
rabbitmqctl add_user myservice mypassword

# 권한 설정: /test vhost에서 모든 작업 허용
rabbitmqctl set_permissions -p /test myservice ".*" ".*" ".*"

# 권한 확인
rabbitmqctl list_permissions -p /test
```

---

## 1.8 확인 질문

다음 질문에 답할 수 있으면 이 모듈을 이해한 것입니다.

**Q1**: RabbitMQ에서 Authentication과 Authorization의 차이를 한 문장으로 설명하세요.

**Q2**: Internal Database 방식으로는 왜 "이 사용자는 자신의 tenant ID가 포함된
queue에만 접근 가능" 같은 규칙을 구현하기 어려운가요?

**Q3**: Amazon MQ for RabbitMQ와 일반 RabbitMQ의 설정 방식 차이는 무엇인가요?

**Q4**: `auth_backends.1 = rabbit_auth_backend_ldap`과
`auth_backends.2 = rabbit_auth_backend_internal`을 동시에 설정하면
어떤 순서로 인증이 진행되나요?

---

## 답변 가이드

**A1**: Authentication은 "이 사용자가 존재하는가 (신원 확인)", Authorization은
"이 사용자가 이 작업을 할 권한이 있는가 (권한 확인)"입니다.

**A2**: Internal DB의 권한은 정규식 패턴을 미리 저장해두는 방식입니다.
"사용자의 tenant_id를 런타임에 조회해서 동적으로 결정"하는 로직을
정규식 패턴만으로는 표현할 수 없습니다. 외부 시스템과의 연동이 필요합니다.

**A3**: 일반 RabbitMQ는 서버의 `rabbitmq.conf` 파일을 직접 편집합니다.
Amazon MQ는 AWS 콘솔/API를 통해 Configuration 리소스로 관리하며,
플러그인 활성화도 AWS API를 통해서만 가능합니다.

**A4**: LDAP을 먼저 시도하고, LDAP이 실패하면 Internal DB를 시도합니다.
단, 체인 방식은 인증(Authentication)과 인가(Authorization)를 분리해서
설정할 수도 있습니다. (예: 인증은 LDAP, 인가는 Internal)

---

## 다음 모듈

다음 모듈에서는 `rabbitmq_auth_backend_http` 플러그인이 어떻게 동작하는지,
4가지 콜백 엔드포인트가 정확히 어떤 역할을 하는지 배웁니다.

[-> 모듈 2: rabbitmq_auth_backend_http 플러그인 이해](./02_auth_backend_http.md)
