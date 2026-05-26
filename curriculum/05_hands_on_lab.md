# 모듈 5: 단계별 실습 가이드

## 학습 목표

- Docker Compose로 RabbitMQ + Auth Server 로컬 환경을 구성할 수 있다
- Go와 Python으로 동작하는 Auth callback 서버를 직접 구현할 수 있다
- 실제 AMQP 연결이 Auth callback을 거쳐 처리되는 것을 눈으로 확인한다
- 정상/비정상 케이스를 테스트하여 플러그인의 동작을 이해한다

---

## 5.1 실습 환경 구성도

```
[로컬 Docker 환경]

docker-compose network: rabbitmq-test-net

┌──────────────────────────────────────────────────────────────────┐
│  localhost                                                       │
│                                                                  │
│  ┌─────────────────────┐    ┌─────────────────────────────────┐  │
│  │  RabbitMQ           │    │  Auth Server (Python/Go)        │  │
│  │  Port: 5672 (AMQP)  │    │  Port: 8080                     │  │
│  │  Port: 15672 (UI)   │    │                                 │  │
│  │                     │    │  /auth/user                     │  │
│  │  설정:              │    │  /auth/vhost                    │  │
│  │  auth_http.user_path│───>│  /auth/resource                 │  │
│  │  = http://auth-     │    │  /auth/topic                    │  │
│  │    server:8080/     │    │                                 │  │
│  │    auth/user        │    │  (비즈니스 로직 포함)            │  │
│  └─────────────────────┘    └─────────────────────────────────┘  │
│           ^                                                       │
│           |                                                       │
│  ┌────────┴────────────────────────────────────────────────────┐  │
│  │  AMQP 테스트 클라이언트 (Python 스크립트)                    │  │
│  └─────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 5.2 디렉토리 구조

```bash
mkdir -p ~/rabbitmq-auth-lab/{auth-server,rabbitmq-config,test-client}
cd ~/rabbitmq-auth-lab
```

```
rabbitmq-auth-lab/
├── docker-compose.yml
├── rabbitmq-config/
│   ├── rabbitmq.conf          # RabbitMQ 설정 (auth_http 활성화)
│   └── enabled_plugins        # 플러그인 활성화 목록
├── auth-server/
│   ├── Dockerfile
│   ├── main.py                # Python Auth Server
│   ├── main.go                # Go Auth Server (선택)
│   └── requirements.txt
└── test-client/
    ├── test_connection.py     # AMQP 연결 테스트
    └── test_scenarios.py      # 다양한 시나리오 테스트
```

---

## 5.3 Docker Compose 설정

```yaml
# docker-compose.yml

version: '3.8'

networks:
  rabbitmq-test-net:
    driver: bridge

services:

  # ---- RabbitMQ ----
  rabbitmq:
    image: rabbitmq:3.13-management
    container_name: rabbitmq
    ports:
      - "5672:5672"    # AMQP
      - "15672:15672"  # 관리 UI
    volumes:
      - ./rabbitmq-config/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf:ro
      - ./rabbitmq-config/enabled_plugins:/etc/rabbitmq/enabled_plugins:ro
    environment:
      # auth_http 플러그인 활성화 시 guest 계정으로 기본 로그인은 안됨
      # 그래서 admin 계정을 설정해 관리 UI는 이걸로 접근
      RABBITMQ_DEFAULT_USER: admin
      RABBITMQ_DEFAULT_PASS: adminpassword
    networks:
      - rabbitmq-test-net
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    depends_on:
      auth-server:
        condition: service_healthy

  # ---- Auth Server ----
  auth-server:
    build:
      context: ./auth-server
      dockerfile: Dockerfile
    container_name: auth-server
    ports:
      - "8080:8080"
    networks:
      - rabbitmq-test-net
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 5s
      timeout: 3s
      retries: 5
```

---

## 5.4 RabbitMQ 설정 파일

```ini
# rabbitmq-config/rabbitmq.conf

## =============================================
## Authentication Backend 설정
## =============================================

# auth_http를 primary backend로 사용
# internal은 fallback (관리 목적의 admin 계정용)
auth_backends.1 = rabbit_auth_backend_http
auth_backends.2 = rabbit_auth_backend_internal

## =============================================
## Auth HTTP Server URL 설정
## =============================================

# HTTP 메서드 (POST 권장)
auth_http.http_method = post

# 각 콜백 URL (docker-compose network에서 auth-server 컨테이너명으로 접근)
auth_http.user_path     = http://auth-server:8080/auth/user
auth_http.vhost_path    = http://auth-server:8080/auth/vhost
auth_http.resource_path = http://auth-server:8080/auth/resource
auth_http.topic_path    = http://auth-server:8080/auth/topic

## =============================================
## 로깅 설정 (학습용: verbose 로그)
## =============================================
log.console = true
log.console.level = debug
```

```
# rabbitmq-config/enabled_plugins
# 한 줄로 작성 (개행 없이)
[rabbitmq_auth_backend_http,rabbitmq_management].
```

---

## 5.5 Auth Server 구현 (Python - 상세 로깅 포함)

```python
# auth-server/main.py

from flask import Flask, request, jsonify
import logging
import json
from datetime import datetime

# =============================================
# 로깅 설정
# =============================================
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s [%(levelname)s] %(message)s'
)
logger = logging.getLogger(__name__)

app = Flask(__name__)

# =============================================
# 사용자 데이터베이스 (실제 환경에서는 외부 DB)
# =============================================
USERS = {
    "alice": {
        "password": "alice123",
        "tags": ["management"],
        "allowed_vhosts": ["/", "tenant-a"],
        "tenant_id": "tenant-a"
    },
    "bob": {
        "password": "bob456",
        "tags": [],
        "allowed_vhosts": ["tenant-b"],
        "tenant_id": "tenant-b"
    },
    "admin": {
        "password": "adminpassword",
        "tags": ["administrator", "management", "monitoring"],
        "allowed_vhosts": ["*"],  # 모든 vhost 허용
        "tenant_id": None
    },
    "service-worker": {
        "password": "worker789",
        "tags": [],
        "allowed_vhosts": ["jobs"],
        "tenant_id": "shared"
    }
}


# =============================================
# 헬퍼 함수
# =============================================
def log_request(endpoint, params):
    """요청 로깅"""
    logger.info(f"{'='*50}")
    logger.info(f"[{endpoint}] 요청 수신")
    for key, value in params.items():
        if key == 'password':
            logger.info(f"  {key}: {'*' * len(value)}")
        else:
            logger.info(f"  {key}: {value}")

def log_response(endpoint, response):
    """응답 로깅"""
    logger.info(f"[{endpoint}] 응답: {response}")
    logger.info(f"{'='*50}")


# =============================================
# /auth/user - 사용자 인증
# =============================================
@app.route('/auth/user', methods=['POST'])
def auth_user():
    username = request.form.get('username', '')
    password = request.form.get('password', '')
    client_ip = request.form.get('client_ip', '')

    log_request('/auth/user', {
        'username': username,
        'password': password,
        'client_ip': client_ip
    })

    # 사용자 존재 여부 확인
    if username not in USERS:
        response = "deny"
        log_response('/auth/user', response)
        return response, 200

    # 비밀번호 확인
    user = USERS[username]
    if user['password'] != password:
        response = "deny"
        log_response('/auth/user', response)
        return response, 200

    # 허용: 태그 포함하여 반환
    tags = user.get('tags', [])
    if tags:
        response = f"allow {' '.join(tags)}"
    else:
        response = "allow"

    log_response('/auth/user', response)
    return response, 200


# =============================================
# /auth/vhost - vhost 접근 인가
# =============================================
@app.route('/auth/vhost', methods=['POST'])
def auth_vhost():
    username = request.form.get('username', '')
    vhost = request.form.get('vhost', '')
    ip = request.form.get('ip', '')

    log_request('/auth/vhost', {
        'username': username,
        'vhost': vhost,
        'ip': ip
    })

    if username not in USERS:
        response = "deny"
        log_response('/auth/vhost', response)
        return response, 200

    user = USERS[username]
    allowed_vhosts = user.get('allowed_vhosts', [])

    # '*' 는 모든 vhost 허용
    if '*' in allowed_vhosts:
        response = "allow"
    elif vhost in allowed_vhosts:
        response = "allow"
    else:
        response = "deny"

    log_response('/auth/vhost', response)
    return response, 200


# =============================================
# /auth/resource - 리소스 접근 인가
# =============================================
@app.route('/auth/resource', methods=['POST'])
def auth_resource():
    username = request.form.get('username', '')
    vhost = request.form.get('vhost', '')
    resource = request.form.get('resource', '')   # 'queue' or 'exchange'
    name = request.form.get('name', '')           # 리소스 이름
    permission = request.form.get('permission', '')  # 'configure', 'write', 'read'

    log_request('/auth/resource', {
        'username': username,
        'vhost': vhost,
        'resource': resource,
        'name': name,
        'permission': permission
    })

    if username not in USERS:
        response = "deny"
        log_response('/auth/resource', response)
        return response, 200

    user = USERS[username]
    tenant_id = user.get('tenant_id')

    # admin은 모두 허용
    if 'administrator' in user.get('tags', []):
        response = "allow"
        log_response('/auth/resource', response)
        return response, 200

    if resource == 'queue':
        # 규칙 1: 자신의 tenant prefix가 붙은 queue는 모든 권한 허용
        if tenant_id and name.startswith(f"{tenant_id}_"):
            response = "allow"
        # 규칙 2: amq.* 내부 exchange는 허용
        elif name.startswith("amq."):
            response = "allow"
        # 규칙 3: shared_ 로 시작하는 queue는 read만 허용
        elif name.startswith("shared_") and permission == "read":
            response = "allow"
        else:
            response = "deny"

    elif resource == 'exchange':
        # exchange는 amq.* 기본 exchange만 허용
        if name.startswith("amq.") or name == "":
            response = "allow"
        elif tenant_id and name.startswith(f"{tenant_id}_"):
            response = "allow"
        else:
            response = "deny"

    else:
        response = "deny"

    log_response('/auth/resource', response)
    return response, 200


# =============================================
# /auth/topic - topic 라우팅 키 인가
# =============================================
@app.route('/auth/topic', methods=['POST'])
def auth_topic():
    username = request.form.get('username', '')
    vhost = request.form.get('vhost', '')
    resource = request.form.get('resource', '')
    name = request.form.get('name', '')           # exchange 이름
    permission = request.form.get('permission', '')  # 'write' or 'read'
    routing_key = request.form.get('routing_key', '')

    log_request('/auth/topic', {
        'username': username,
        'vhost': vhost,
        'resource': resource,
        'name': name,
        'permission': permission,
        'routing_key': routing_key
    })

    if username not in USERS:
        response = "deny"
        log_response('/auth/topic', response)
        return response, 200

    user = USERS[username]
    tenant_id = user.get('tenant_id')

    # admin은 모두 허용
    if 'administrator' in user.get('tags', []):
        response = "allow"
        log_response('/auth/topic', response)
        return response, 200

    if permission == "write":
        # 발행: 자신의 tenant로 시작하는 routing_key만 허용
        if tenant_id and routing_key.startswith(f"{tenant_id}."):
            response = "allow"
        else:
            response = "deny"
    else:
        # 구독: 자신의 tenant 또는 shared 구독 허용
        if tenant_id and (routing_key.startswith(f"{tenant_id}.") or
                         routing_key.startswith("shared.")):
            response = "allow"
        else:
            response = "deny"

    log_response('/auth/topic', response)
    return response, 200


# =============================================
# /health - 헬스체크
# =============================================
@app.route('/health', methods=['GET'])
def health():
    return jsonify({"status": "ok", "timestamp": datetime.now().isoformat()})


if __name__ == '__main__':
    logger.info("Auth Server 시작 (port 8080)")
    app.run(host='0.0.0.0', port=8080, debug=True)
```

```
# auth-server/requirements.txt
flask==3.0.0
```

```dockerfile
# auth-server/Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY main.py .

EXPOSE 8080

CMD ["python", "main.py"]
```

---

## 5.6 Auth Server 구현 (Go 버전)

```go
// auth-server/main.go

package main

import (
	"fmt"
	"log"
	"net/http"
	"os"
	"strings"
)

// =============================================
// 사용자 데이터 구조
// =============================================
type User struct {
	Password      string
	Tags          []string
	AllowedVhosts []string
	TenantID      string
}

// 사용자 데이터베이스
var users = map[string]User{
	"alice": {
		Password:      "alice123",
		Tags:          []string{"management"},
		AllowedVhosts: []string{"/", "tenant-a"},
		TenantID:      "tenant-a",
	},
	"bob": {
		Password:      "bob456",
		Tags:          []string{},
		AllowedVhosts: []string{"tenant-b"},
		TenantID:      "tenant-b",
	},
	"admin": {
		Password:      "adminpassword",
		Tags:          []string{"administrator", "management", "monitoring"},
		AllowedVhosts: []string{"*"},
		TenantID:      "",
	},
}

// =============================================
// 헬퍼 함수
// =============================================
func contains(slice []string, item string) bool {
	for _, s := range slice {
		if s == item {
			return true
		}
	}
	return false
}

func hasTag(user User, tag string) bool {
	return contains(user.Tags, tag)
}

func respondDeny(w http.ResponseWriter, endpoint string, reason string) {
	log.Printf("[%s] DENY: %s", endpoint, reason)
	fmt.Fprint(w, "deny")
}

func respondAllow(w http.ResponseWriter, endpoint string) {
	log.Printf("[%s] ALLOW", endpoint)
	fmt.Fprint(w, "allow")
}

// =============================================
// /auth/user
// =============================================
func authUser(w http.ResponseWriter, r *http.Request) {
	if err := r.ParseForm(); err != nil {
		respondDeny(w, "/auth/user", "form parse error")
		return
	}

	username := r.FormValue("username")
	password := r.FormValue("password")
	clientIP := r.FormValue("client_ip")

	log.Printf("[/auth/user] username=%s client_ip=%s", username, clientIP)

	user, exists := users[username]
	if !exists {
		respondDeny(w, "/auth/user", "user not found")
		return
	}

	if user.Password != password {
		respondDeny(w, "/auth/user", "wrong password")
		return
	}

	if len(user.Tags) > 0 {
		response := "allow " + strings.Join(user.Tags, " ")
		log.Printf("[/auth/user] ALLOW with tags: %v", user.Tags)
		fmt.Fprint(w, response)
	} else {
		respondAllow(w, "/auth/user")
	}
}

// =============================================
// /auth/vhost
// =============================================
func authVhost(w http.ResponseWriter, r *http.Request) {
	if err := r.ParseForm(); err != nil {
		respondDeny(w, "/auth/vhost", "form parse error")
		return
	}

	username := r.FormValue("username")
	vhost := r.FormValue("vhost")

	log.Printf("[/auth/vhost] username=%s vhost=%s", username, vhost)

	user, exists := users[username]
	if !exists {
		respondDeny(w, "/auth/vhost", "user not found")
		return
	}

	if contains(user.AllowedVhosts, "*") || contains(user.AllowedVhosts, vhost) {
		respondAllow(w, "/auth/vhost")
	} else {
		respondDeny(w, "/auth/vhost", fmt.Sprintf("vhost %s not allowed", vhost))
	}
}

// =============================================
// /auth/resource
// =============================================
func authResource(w http.ResponseWriter, r *http.Request) {
	if err := r.ParseForm(); err != nil {
		respondDeny(w, "/auth/resource", "form parse error")
		return
	}

	username := r.FormValue("username")
	resource := r.FormValue("resource")
	name := r.FormValue("name")
	permission := r.FormValue("permission")

	log.Printf("[/auth/resource] username=%s resource=%s name=%s permission=%s",
		username, resource, name, permission)

	user, exists := users[username]
	if !exists {
		respondDeny(w, "/auth/resource", "user not found")
		return
	}

	// admin은 모두 허용
	if hasTag(user, "administrator") {
		respondAllow(w, "/auth/resource")
		return
	}

	tenantID := user.TenantID

	switch resource {
	case "queue":
		if tenantID != "" && strings.HasPrefix(name, tenantID+"_") {
			respondAllow(w, "/auth/resource")
		} else if strings.HasPrefix(name, "amq.") {
			respondAllow(w, "/auth/resource")
		} else if strings.HasPrefix(name, "shared_") && permission == "read" {
			respondAllow(w, "/auth/resource")
		} else {
			respondDeny(w, "/auth/resource", fmt.Sprintf("queue %s not allowed for %s", name, username))
		}
	case "exchange":
		if strings.HasPrefix(name, "amq.") || name == "" {
			respondAllow(w, "/auth/resource")
		} else if tenantID != "" && strings.HasPrefix(name, tenantID+"_") {
			respondAllow(w, "/auth/resource")
		} else {
			respondDeny(w, "/auth/resource", fmt.Sprintf("exchange %s not allowed", name))
		}
	default:
		respondDeny(w, "/auth/resource", fmt.Sprintf("unknown resource type: %s", resource))
	}
}

// =============================================
// /auth/topic
// =============================================
func authTopic(w http.ResponseWriter, r *http.Request) {
	if err := r.ParseForm(); err != nil {
		respondDeny(w, "/auth/topic", "form parse error")
		return
	}

	username := r.FormValue("username")
	permission := r.FormValue("permission")
	routingKey := r.FormValue("routing_key")

	log.Printf("[/auth/topic] username=%s permission=%s routing_key=%s",
		username, permission, routingKey)

	user, exists := users[username]
	if !exists {
		respondDeny(w, "/auth/topic", "user not found")
		return
	}

	if hasTag(user, "administrator") {
		respondAllow(w, "/auth/topic")
		return
	}

	tenantID := user.TenantID

	if permission == "write" {
		if tenantID != "" && strings.HasPrefix(routingKey, tenantID+".") {
			respondAllow(w, "/auth/topic")
		} else {
			respondDeny(w, "/auth/topic", fmt.Sprintf("routing_key %s not allowed for write", routingKey))
		}
	} else {
		if tenantID != "" && (strings.HasPrefix(routingKey, tenantID+".") ||
			strings.HasPrefix(routingKey, "shared.")) {
			respondAllow(w, "/auth/topic")
		} else {
			respondDeny(w, "/auth/topic", fmt.Sprintf("routing_key %s not allowed for read", routingKey))
		}
	}
}

// =============================================
// /health
// =============================================
func health(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, `{"status":"ok"}`)
}

// =============================================
// main
// =============================================
func main() {
	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}

	http.HandleFunc("/auth/user", authUser)
	http.HandleFunc("/auth/vhost", authVhost)
	http.HandleFunc("/auth/resource", authResource)
	http.HandleFunc("/auth/topic", authTopic)
	http.HandleFunc("/health", health)

	log.Printf("Auth Server 시작 (port %s)", port)
	log.Fatal(http.ListenAndServe(":"+port, nil))
}
```

---

## 5.7 테스트 클라이언트

```python
# test-client/test_connection.py
# pip install pika

import pika
import sys

def test_connection(username, password, vhost="/"):
    """AMQP 연결 테스트"""
    print(f"\n{'='*60}")
    print(f"테스트: username={username}, vhost={vhost}")
    print(f"{'='*60}")

    try:
        credentials = pika.PlainCredentials(username, password)
        parameters = pika.ConnectionParameters(
            host='localhost',
            port=5672,
            virtual_host=vhost,
            credentials=credentials,
            connection_attempts=1,
            retry_delay=1,
            socket_timeout=5,
        )

        connection = pika.BlockingConnection(parameters)
        print(f"[성공] {username} 연결 성공!")
        return connection

    except pika.exceptions.AMQPConnectionError as e:
        print(f"[실패] 연결 거부: {e}")
        return None
    except Exception as e:
        print(f"[오류] {type(e).__name__}: {e}")
        return None


def test_queue_operations(connection, queue_name, username):
    """Queue 작업 테스트"""
    try:
        channel = connection.channel()

        # Queue 선언 시도
        print(f"\n[테스트] queue '{queue_name}' 선언 시도...")
        channel.queue_declare(queue=queue_name, durable=True)
        print(f"[성공] queue 선언됨")

        # 메시지 발행 시도
        print(f"[테스트] queue '{queue_name}'에 메시지 발행 시도...")
        channel.basic_publish(
            exchange='',
            routing_key=queue_name,
            body=f'테스트 메시지 from {username}'
        )
        print(f"[성공] 메시지 발행됨")

        # 메시지 소비 시도
        print(f"[테스트] queue '{queue_name}'에서 메시지 소비 시도...")
        method, properties, body = channel.basic_get(queue=queue_name, auto_ack=True)
        if body:
            print(f"[성공] 메시지 수신: {body.decode()}")
        else:
            print(f"[정보] 큐가 비어있음")

        channel.close()
        return True

    except pika.exceptions.ChannelClosedByBroker as e:
        print(f"[실패] 작업 거부됨: {e}")
        return False
    except Exception as e:
        print(f"[오류] {type(e).__name__}: {e}")
        return False


if __name__ == "__main__":
    print("\n" + "="*60)
    print("RabbitMQ HTTP Auth Backend 테스트")
    print("="*60)

    # ---- 테스트 1: alice 정상 연결 ----
    print("\n[테스트 1] alice 정상 연결")
    conn = test_connection("alice", "alice123", "/")
    if conn:
        # alice의 tenant는 'tenant-a'
        # tenant-a_ 로 시작하는 queue는 허용
        test_queue_operations(conn, "tenant-a_orders", "alice")
        # 다른 tenant queue는 거부
        test_queue_operations(conn, "tenant-b_orders", "alice")
        conn.close()

    # ---- 테스트 2: 잘못된 비밀번호 ----
    print("\n[테스트 2] 잘못된 비밀번호")
    test_connection("alice", "wrongpassword", "/")

    # ---- 테스트 3: bob (tenant-b vhost) ----
    print("\n[테스트 3] bob이 tenant-b vhost 연결")
    # vhost를 미리 생성해야 함 (admin으로 생성)
    admin_conn = test_connection("admin", "adminpassword", "/")
    if admin_conn:
        channel = admin_conn.channel()
        # tenant-b vhost 생성은 관리 API로 해야 함 (pika로는 불가)
        print("[정보] vhost 생성은 관리 UI(http://localhost:15672)에서 직접 해주세요")
        admin_conn.close()

    # ---- 테스트 4: 존재하지 않는 사용자 ----
    print("\n[테스트 4] 존재하지 않는 사용자")
    test_connection("unknown-user", "anything", "/")

    # ---- 테스트 5: admin 연결 후 모든 작업 허용 확인 ----
    print("\n[테스트 5] admin 연결 - 모든 queue 접근 허용")
    conn = test_connection("admin", "adminpassword", "/")
    if conn:
        test_queue_operations(conn, "any-queue-name", "admin")
        test_queue_operations(conn, "tenant-a_orders", "admin")
        test_queue_operations(conn, "tenant-b_orders", "admin")
        conn.close()

    print("\n" + "="*60)
    print("테스트 완료. auth-server 로그를 확인하세요:")
    print("docker logs auth-server -f")
    print("="*60)
```

---

## 5.8 실행 순서

### Step 1: 환경 시작

```bash
# 프로젝트 디렉토리로 이동
cd ~/rabbitmq-auth-lab

# 이미지 빌드 및 컨테이너 시작
docker-compose up --build -d

# 상태 확인
docker-compose ps

# 예상 출력:
# NAME           COMMAND                  SERVICE        STATUS          PORTS
# auth-server    "python main.py"         auth-server    Up (healthy)    0.0.0.0:8080->8080/tcp
# rabbitmq       "docker-entrypoint.s…"   rabbitmq       Up (healthy)    0.0.0.0:5672->5672/tcp, 0.0.0.0:15672->15672/tcp
```

### Step 2: 로그 확인 (두 창에서 동시에)

```bash
# 창 1: RabbitMQ 로그
docker logs rabbitmq -f

# 창 2: Auth Server 로그
docker logs auth-server -f
```

### Step 3: curl로 Auth Server 직접 테스트

```bash
# /auth/user 테스트 - 성공 케이스
curl -s -X POST http://localhost:8080/auth/user \
  -d "username=alice&password=alice123&client_ip=127.0.0.1"
# 예상 출력: allow management

# /auth/user 테스트 - 실패 케이스
curl -s -X POST http://localhost:8080/auth/user \
  -d "username=alice&password=wrongpass&client_ip=127.0.0.1"
# 예상 출력: deny

# /auth/vhost 테스트
curl -s -X POST http://localhost:8080/auth/vhost \
  -d "username=alice&vhost=/&ip=127.0.0.1"
# 예상 출력: allow

# /auth/resource 테스트 - 허용
curl -s -X POST http://localhost:8080/auth/resource \
  -d "username=alice&vhost=/&resource=queue&name=tenant-a_orders&permission=write"
# 예상 출력: allow

# /auth/resource 테스트 - 거부
curl -s -X POST http://localhost:8080/auth/resource \
  -d "username=alice&vhost=/&resource=queue&name=tenant-b_orders&permission=write"
# 예상 출력: deny
```

### Step 4: RabbitMQ 관리 UI 확인

```
1. http://localhost:15672 접속
2. admin / adminpassword 로 로그인
3. Admin -> Users 탭에서 사용자 목록 확인
   -> auth_http 백엔드가 활성화되어 있어도 admin은 internal backend로 로그인
4. Connections 탭 (비어있음, 아직 연결 없음)
```

### Step 5: AMQP 연결 테스트

```bash
# 테스트 클라이언트 의존성 설치
pip install pika

# 테스트 실행
python test-client/test_connection.py
```

---

## 5.9 테스트 시나리오 및 예상 결과

```
[예상 로그 흐름 - alice 연결 시]

auth-server 로그:
==================================================
[/auth/user] 요청 수신
  username: alice
  password: ****
  client_ip: 172.20.0.3
[/auth/user] ALLOW with tags: ['management']
==================================================
==================================================
[/auth/vhost] 요청 수신
  username: alice
  vhost: /
  ip: 172.20.0.3
[/auth/vhost] ALLOW
==================================================
==================================================
[/auth/resource] 요청 수신
  username: alice
  vhost: /
  resource: queue
  name: tenant-a_orders
  permission: configure
[/auth/resource] ALLOW
==================================================
```

---

## 5.10 고급 테스트: Topic Exchange

```python
# test-client/test_topic.py
import pika

def test_topic_routing():
    """Topic Exchange를 통한 메시지 라우팅 테스트"""

    credentials = pika.PlainCredentials("alice", "alice123")
    conn = pika.BlockingConnection(
        pika.ConnectionParameters('localhost', 5672, '/', credentials)
    )
    channel = conn.channel()

    # Topic exchange 선언
    channel.exchange_declare(exchange='amq.topic', exchange_type='topic', passive=True)

    # alice는 tenant-a.* routing key로만 발행 가능해야 함
    print("[테스트] tenant-a.order.new 로 발행 시도 (허용 예상)")
    try:
        channel.basic_publish(
            exchange='amq.topic',
            routing_key='tenant-a.order.new',
            body='새 주문!'
        )
        print("[성공] 발행됨")
    except Exception as e:
        print(f"[실패] {e}")

    print("[테스트] tenant-b.order.new 로 발행 시도 (거부 예상)")
    try:
        channel.basic_publish(
            exchange='amq.topic',
            routing_key='tenant-b.order.new',
            body='다른 tenant 주문 시도'
        )
        # 이 경우 바로 오류가 발생하지 않을 수 있음
        # channel.close() 후 새 channel에서 확인 필요
        print("[경고] 즉시 오류 없음 - channel 닫힐 수 있음")
    except pika.exceptions.ChannelClosedByBroker as e:
        print(f"[예상된 실패] Channel이 닫힘: {e}")

    conn.close()

if __name__ == "__main__":
    test_topic_routing()
```

---

## 5.11 문제 해결 가이드

### 문제 1: RabbitMQ가 Auth Server에 연결 못 함

```bash
# 증상: docker logs rabbitmq 에서 다음과 같은 오류
# Error in HTTP auth: {error,{failed_connect,...}}

# 원인 확인
docker exec rabbitmq curl -s http://auth-server:8080/health
# 응답이 없으면 -> auth-server 컨테이너 상태 확인

docker inspect auth-server | grep -i health
# unhealthy 이면 -> main.py 코드 오류 확인
docker logs auth-server
```

### 문제 2: auth_backends 설정이 적용 안 됨

```bash
# 설정 확인
docker exec rabbitmq cat /etc/rabbitmq/rabbitmq.conf

# 플러그인 활성화 확인
docker exec rabbitmq rabbitmq-plugins list | grep auth_backend_http
# 결과에 [E*] rabbitmq_auth_backend_http 가 있어야 함

# 플러그인 수동 활성화 (enabled_plugins 파일이 제대로 적용 안 된 경우)
docker exec rabbitmq rabbitmq-plugins enable rabbitmq_auth_backend_http
```

### 문제 3: AMQP 연결이 항상 실패

```bash
# auth-server 로그에서 deny 응답 확인
docker logs auth-server --tail 20

# rabbitmq.conf의 URL이 올바른지 확인
docker exec rabbitmq cat /etc/rabbitmq/rabbitmq.conf | grep auth_http
```

---

## 5.12 실습 과제

### 과제 5-1: 새 권한 규칙 추가

Auth Server에 다음 규칙을 추가하고 테스트하세요:
- `service-worker` 사용자는 `jobs_` prefix queue에만 접근 가능
- `service-worker`는 `configure` 권한은 없고 `write`와 `read`만 허용

### 과제 5-2: 캐시 플러그인 추가

`rabbitmq.conf`에 `rabbit_auth_backend_cache`를 추가하여
Auth Server 호출 횟수가 줄어드는 것을 확인하세요.

```ini
# 수정할 내용 (rabbitmq.conf)
auth_backends.1 = rabbit_auth_backend_cache
auth_cache.cached_backend = rabbit_auth_backend_http
auth_cache.cache_ttl = 30000  # 30초

auth_http.user_path     = http://auth-server:8080/auth/user
# ...
```

메시지를 10개 발행한 후 auth-server 로그에서
/auth/resource 호출 횟수가 10회보다 적은지 확인하세요.

### 과제 5-3: Auth Server 다운 시 동작 확인

```bash
# Auth Server 중지
docker stop auth-server

# 새 AMQP 연결 시도
python test-client/test_connection.py
# 예상: 연결 실패 (Fail-closed)

# Auth Server 재시작
docker start auth-server
```

---

## 5.13 확인 질문

**Q1**: docker-compose에서 `depends_on: auth-server: condition: service_healthy`를
설정한 이유는 무엇인가요?

**Q2**: Auth Server가 `200 OK`와 함께 `deny`를 반환하는 것과
`401 Unauthorized`를 반환하는 것의 차이는 무엇인가요?

**Q3**: `auth_backends.1 = rabbit_auth_backend_http`와
`auth_backends.2 = rabbit_auth_backend_internal`을 함께 설정했을 때,
`admin` / `adminpassword`로 연결하면 어떤 순서로 처리되나요?

**Q4**: Auth Server가 /auth/resource 요청에 응답하는 데 3초가 걸린다면
RabbitMQ에서는 어떤 일이 발생하나요?

---

## 답변 가이드

**A1**: RabbitMQ가 시작할 때 즉시 Auth Server에 연결을 시도합니다.
Auth Server가 아직 준비되지 않은 상태에서 RabbitMQ가 시작되면
연결 오류가 발생합니다. `service_healthy` 조건으로 Auth Server의
헬스체크가 통과된 후에 RabbitMQ를 시작하도록 보장합니다.

**A2**: RabbitMQ는 HTTP 상태 코드가 아닌 응답 본문(`allow`/`deny`)으로 판단합니다.
`200 + deny`는 명시적 거부입니다. `401`은 HTTP 오류로 처리되어 역시 거부됩니다.
하지만 명시적으로 `deny`를 반환하는 것이 로그 추적에 유리하고 의도가 명확합니다.

**A3**: http backend를 먼저 시도합니다. Auth Server의 USERS 딕셔너리에 `admin`이 있다면
http backend에서 처리됩니다. 없다면(또는 http backend가 deny하면) internal backend를
시도합니다. 이 실습에서는 USERS에 `admin`이 있으므로 http에서 처리됩니다.

**A4**: 기본 설정에서 RabbitMQ auth_http 타임아웃은 약 5초입니다.
3초 응답은 허용 범위이지만, 클라이언트 입장에서는 연결이 3초간 블로킹됩니다.
초당 수천 건의 메시지를 처리하는 환경에서는 3초 지연이 심각한 문제를 일으킵니다.
이것이 캐시 플러그인이 필요한 이유입니다.

---

## 다음 모듈

로컬 실습을 완료했다면, 이제 실제 Amazon MQ 환경에 배포하는 방법을 배웁니다.

[-> 모듈 6: Amazon MQ 실제 적용](./06_amazon_mq_deployment.md)
