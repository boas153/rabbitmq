# RabbitMQ HTTP Auth Backend 학습 커리큘럼

## 개요

이 커리큘럼은 Amazon MQ for RabbitMQ 4.2 환경에서 `rabbitmq_auth_backend_http` 플러그인을
사용하여 vhost/queue 단위 동적 권한 제어를 구현하려는 엔지니어를 위해 설계되었습니다.

### 학습 목표

이 커리큘럼을 완료하면 다음을 할 수 있습니다:

1. RabbitMQ의 인증/인가 메커니즘을 설명할 수 있다
2. `rabbitmq_auth_backend_http` 플러그인의 4가지 콜백 흐름을 이해한다
3. Amazon MQ의 네트워크 제약 (AWS 관리 VPC 격리) 을 정확히 이해한다
4. Internal ALB 접근 불가 문제를 해결하는 두 가지 아키텍처 패턴을 설계할 수 있다
5. Docker Compose로 로컬 환경에서 전체 플로우를 테스트할 수 있다
6. 실제 Amazon MQ 환경에 Internet-facing Auth Proxy를 배포할 수 있다

### 전제 조건

- AWS 기본 개념 (VPC, ALB, EKS) 이해
- Docker, Docker Compose 사용 경험
- Go 또는 Python 기본 코딩 능력
- RabbitMQ 기본 사용 경험 (연결, 메시지 발행/구독)

---

## 현재 상황 요약

```
[현재 문제]

Amazon MQ Broker (AWS 관리 VPC)
        |
        | HTTP 콜백 시도
        v
Internal ALB (Customer VPC) <-- 접근 불가!
        |
        v
EKS orchestrator

오류 원인: Amazon MQ broker는 AWS 내부 관리 VPC에서 실행되며,
           Customer VPC의 내부 리소스에 직접 outbound HTTP를 보낼 수 없음
```

---

## 목차

| 모듈 | 제목 | 파일 | 소요 시간 |
|------|------|------|-----------|
| 1 | RabbitMQ 인증 기초 | `01_rabbitmq_auth_basics.md` | 30분 |
| 2 | rabbitmq_auth_backend_http 플러그인 이해 | `02_auth_backend_http.md` | 60분 |
| 3 | Amazon MQ 네트워크 아키텍처 이해 | `03_amazon_mq_network.md` | 45분 |
| 4 | 해결 설계 패턴 | `04_solution_patterns.md` | 60분 |
| 5 | 단계별 실습 가이드 | `05_hands_on_lab.md` | 120분 |
| 6 | Amazon MQ 실제 적용 | `06_amazon_mq_deployment.md` | 90분 |

총 예상 학습 시간: 약 6~7시간

---

## 학습 경로

```
[시작]
  |
  v
모듈 1: RabbitMQ가 인증을 어떻게 처리하는가?
  |
  v
모듈 2: HTTP 콜백 방식이란 무엇인가?
  |
  v
모듈 3: 왜 Amazon MQ에서 Internal ALB를 쓸 수 없는가?
  |
  v
모듈 4: 어떤 해결책이 있는가?
  |
  v
모듈 5: 로컬에서 직접 구현해보기
  |
  v
모듈 6: 실제 AWS 환경에 배포하기
  |
  v
[완료]
```

---

## 핵심 개념 용어집

| 용어 | 설명 |
|------|------|
| `rabbitmq_auth_backend_http` | RabbitMQ가 인증/인가 결정을 외부 HTTP 서버에 위임하는 플러그인 |
| `auth_http` | 위 플러그인의 약칭 |
| `vhost` | RabbitMQ의 가상 호스트. 논리적 격리 단위 |
| `Customer VPC` | 사용자가 소유하고 관리하는 AWS VPC |
| `AWS 관리 VPC` | Amazon MQ broker가 실제로 실행되는, AWS가 내부적으로 관리하는 VPC |
| `ENI` | Elastic Network Interface. broker가 Customer VPC와 연결하는 네트워크 인터페이스 |
| `Internet-facing ALB` | 공개 인터넷에서 접근 가능한 Application Load Balancer |
| `Internal ALB` | VPC 내부에서만 접근 가능한 Application Load Balancer |
| `mTLS` | mutual TLS. 클라이언트와 서버 모두 인증서로 서로를 인증하는 방식 |
| `WAF` | Web Application Firewall. IP 허용/차단, SQL injection 방어 등을 담당 |
| `SASE VPN` | Secure Access Service Edge VPN. 오피스 및 원격 근무자 네트워크 보안 |

---

## 각 모듈 미리보기

### 모듈 1: RabbitMQ 인증 기초
RabbitMQ가 기본적으로 사용자명/비밀번호를 내부 데이터베이스에 저장하는 방식부터
시작합니다. "왜 이것만으로는 부족한가?"라는 질문으로 외부 인증의 필요성을 이해합니다.

### 모듈 2: rabbitmq_auth_backend_http 플러그인
경비원이 방문자를 확인할 때 "잠깐만요, 경찰서에 전화해서 확인해볼게요"라고 하는
것과 같은 방식입니다. 4가지 콜백 엔드포인트(/auth/user, /auth/vhost,
/auth/resource, /auth/topic)의 정확한 요청/응답 형식을 배웁니다.

### 모듈 3: Amazon MQ 네트워크 아키텍처
가장 중요한 모듈입니다. Amazon MQ broker가 실제로 어디서 실행되는지,
ENI가 무엇인지, 그리고 왜 Internal ALB에 접근할 수 없는지를 정확히 이해합니다.

### 모듈 4: 해결 설계 패턴
두 가지 실용적인 패턴을 비교합니다:
- 패턴 A: Auth 전용 Internet-facing ALB에 직접 연결
- 패턴 B: 얇은 Auth Proxy가 앞에 서서 Internal Orchestrator에 전달

### 모듈 5: 단계별 실습
Docker Compose로 RabbitMQ + Auth Server를 로컬에서 직접 실행합니다.
Go와 Python 예제 코드로 실제 콜백 서버를 구현해봅니다.

### 모듈 6: Amazon MQ 실제 적용
Terraform 코드와 AWS CLI 명령으로 실제 환경에 배포합니다.
EKS Ingress 설정, ACM 인증서, WAF 규칙까지 완전한 배포 체크리스트를 제공합니다.

---

## 참고 자료

- [RabbitMQ Auth Backend HTTP 공식 문서](https://github.com/rabbitmq/rabbitmq-server/tree/main/deps/rabbitmq_auth_backend_http)
- [Amazon MQ for RabbitMQ 사용 설명서](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/working-with-rabbitmq.html)
- [Amazon MQ 네트워크 격리 문서](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/rabbitmq-broker-architecture.html)
- [RabbitMQ Access Control 문서](https://www.rabbitmq.com/docs/access-control)
