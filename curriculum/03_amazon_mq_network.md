# 모듈 3: Amazon MQ 네트워크 아키텍처 이해

## 학습 목표

- Amazon MQ broker의 실제 실행 위치를 정확히 이해한다
- ENI(Elastic Network Interface)의 역할을 설명할 수 있다
- 왜 broker가 Customer VPC의 Internal ALB에 접근할 수 없는지 설명할 수 있다
- 이 제약이 왜 발생하는지 AWS 아키텍처 관점에서 이해한다

---

## 3.1 비유: 아파트와 우편함

Amazon MQ의 네트워크 구조를 이해하기 위한 비유입니다.

```
[비유: 관리 사무소와 우편함]

건물 전체 구조:
┌─────────────────────────────────────────────────────┐
│  AWS 데이터센터                                      │
│                                                     │
│  ┌──────────────────────┐                           │
│  │  관리 사무소          │  <-- AWS 관리 공간         │
│  │  (AWS 관리 VPC)       │      (고객 접근 불가)      │
│  │                      │                           │
│  │  실제 관리 직원들이   │                           │
│  │  여기서 일함          │                           │
│  │  (RabbitMQ broker)   │                           │
│  └──────────┬───────────┘                           │
│             │ 우편함 (ENI)                          │
│             │ 건물 로비에 설치됨                     │
│  ┌──────────┴───────────┐                           │
│  │  내 아파트 공간       │  <-- Customer VPC          │
│  │  (Customer VPC)      │      (고객이 소유)          │
│  │                      │                           │
│  │  나의 서비스들        │                           │
│  │  (EKS, ALB, etc.)    │                           │
│  └──────────────────────┘                           │
└─────────────────────────────────────────────────────┘
```

**핵심 포인트**: 관리 직원(broker)은 관리 사무소(AWS 관리 VPC)에서 일합니다.
우편함(ENI)을 통해 내 아파트(Customer VPC)로 편지(메시지)를 받을 수 있지만,
관리 직원이 직접 내 아파트 깊은 곳(Internal ALB)으로 걸어 들어올 수는 없습니다.

---

## 3.2 Amazon MQ 실제 네트워크 구조

### 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────┐
│  AWS 리전 (ap-northeast-2)                                       │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  AWS 관리 VPC (고객에게 비공개)                           │   │
│  │  CIDR: 알 수 없음 (AWS 내부)                             │   │
│  │                                                         │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  RabbitMQ Broker Process                         │   │   │
│  │  │                                                  │   │   │
│  │  │  - RabbitMQ 프로세스 실행                         │   │   │
│  │  │  - Auth HTTP 요청 발생 지점                       │   │   │
│  │  │  - 아웃바운드 IP: AWS 관리 VPC의 IP               │   │   │
│  │  │                                                  │   │   │
│  │  │  [Outbound 가능한 목적지]                         │   │   │
│  │  │    - 공개 인터넷 (퍼블릭 IP)                      │   │   │
│  │  │    - [불가] Customer VPC 내부 IP                  │   │   │
│  │  └────────────────────┬────────────────────────────┘   │   │
│  └───────────────────────│─────────────────────────────────┘   │
│                          │                                     │
│                    ENI (Elastic                                 │
│                  Network Interface)                             │
│                    "가상 랜카드"                                │
│                          │                                     │
│  ┌───────────────────────│─────────────────────────────────┐   │
│  │  Customer VPC         │          CIDR: 10.0.0.0/16      │   │
│  │                       │                                 │   │
│  │  ┌────────────────────▼──────────────────────────┐     │   │
│  │  │  Private Subnet (10.0.1.0/24)                  │     │   │
│  │  │                                                │     │   │
│  │  │  [ENI가 배치되는 위치]                          │     │   │
│  │  │  Private IP: 10.0.1.50 (예시)                  │     │   │
│  │  │                                                │     │   │
│  │  │  AMQP 클라이언트는 이 IP로 연결                  │     │   │
│  │  └────────────────────────────────────────────────┘     │   │
│  │                                                         │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  EKS Cluster (10.0.2.0/24)                       │   │   │
│  │  │                                                  │   │   │
│  │  │  [orchestrator Pod]                              │   │   │
│  │  │                                                  │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  │                                                         │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  Internal ALB                                    │   │   │
│  │  │  orchestrator-uat                                │   │   │
│  │  │  IP: 10.0.3.100 (VPC 내부만 접근 가능)            │   │   │
│  │  │                                                  │   │   │
│  │  │  <-- RabbitMQ broker는 여기에 접근 불가!          │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3.3 ENI (Elastic Network Interface) 상세 이해

### ENI란 무엇인가?

ENI는 가상 네트워크 카드(랜카드)입니다. 물리 서버의 이더넷 포트처럼,
VPC 안에서 네트워크 연결을 담당합니다.

```
[물리 세계 비유]

물리 서버:          가상 세계 (AWS):
┌───────────┐      ┌──────────────────┐
│  서버      │      │  EC2 Instance    │
│           │      │                  │
│ [랜카드1] │ <--> │ [ENI-1]          │
│  MAC:AA   │      │  IP: 10.0.1.10   │
│           │      │                  │
│ [랜카드2] │ <--> │ [ENI-2]          │
│  MAC:BB   │      │  IP: 10.0.2.20   │
└───────────┘      └──────────────────┘
```

### Amazon MQ에서 ENI의 역할

```
[Amazon MQ ENI 동작]

1. Amazon MQ broker 생성 시:
   - AWS가 Customer VPC의 지정된 서브넷에 ENI를 생성
   - 이 ENI에 Private IP가 할당됨 (예: 10.0.1.50)
   - 이 IP가 AMQP 연결 엔드포인트가 됨

2. 연결 흐름 (AMQP):
   클라이언트 (10.0.2.100)
       |
       | AMQP 연결: 10.0.1.50:5671
       v
   ENI (10.0.1.50) in Customer VPC
       |
       | AWS 내부 네트워크
       v
   실제 RabbitMQ Broker (AWS 관리 VPC)

3. 왜 이렇게 하는가?
   - 보안: AWS 관리 인프라를 고객에게 노출하지 않음
   - 격리: 여러 고객의 broker가 같은 물리 인프라에 있어도 격리됨
   - 단순함: 고객은 ENI의 IP만 알면 됨
```

---

## 3.4 핵심 제약: 왜 Outbound가 안 되는가?

이것이 가장 중요한 부분입니다. 왜 Auth HTTP 콜백이 Internal ALB로 갈 수 없을까요?

### 네트워크 트래픽 방향 분석

```
[AMQP 연결 - 인바운드, 가능]

AMQP 클라이언트 (Customer VPC)
    |
    | 방향: Customer VPC -> ENI -> AWS 관리 VPC
    | 이것은 "고객 -> broker" 방향
    v
ENI (Customer VPC 내 Private Subnet)
    |
    v
RabbitMQ Broker (AWS 관리 VPC)

결과: 이 방향은 정상 동작


[Auth HTTP 콜백 - 아웃바운드, 불가]

RabbitMQ Broker (AWS 관리 VPC)
    |
    | 방향: AWS 관리 VPC -> ??? -> Customer VPC
    | 이것은 "broker -> 고객 내부 서비스" 방향
    v
    ???
    |
    v
Internal ALB (Customer VPC, 10.0.3.100)

결과: 이 방향은 동작하지 않음!
```

### 기술적 이유 (3가지 계층)

```
[계층 1: 네트워크 계층]

AWS 관리 VPC의 라우팅 테이블:
  - 0.0.0.0/0 -> Internet Gateway (인터넷으로만 나갈 수 있음)
  - 10.0.0.0/16 (Customer VPC CIDR)에 대한 라우트 없음

따라서:
  broker가 10.0.3.100 (Internal ALB)으로 요청을 보내도
  라우팅 경로가 없어서 패킷이 Drop됨


[계층 2: 보안 그룹 계층]

Internal ALB의 보안 그룹:
  인바운드 규칙:
    443 포트: 10.0.0.0/16 (Customer VPC 내부만) 허용

  AWS 관리 VPC의 IP는 10.0.0.0/16 범위 밖에 있음
  -> 보안 그룹 규칙에 걸려서 차단됨


[계층 3: 서비스 설계 계층]

Amazon MQ 공식 문서에 명시:
  "The HTTP server needs to be accessible over the public internet"
  
  AWS가 의도적으로 이 제약을 부과한 것
  (AWS 관리 인프라가 고객 VPC에 직접 접근하는 것은 보안상 문제)
```

---

## 3.5 공식 문서의 제약 조건

Amazon MQ 공식 문서(AWS Docs)에서 명시하는 내용:

```
[AWS 문서 원문 (요약)]

"When using the RabbitMQ HTTP auth backend plugin with Amazon MQ,
the HTTP server that handles authentication requests needs to be
accessible over the public internet."

"Amazon MQ brokers run in an AWS-managed VPC and make outbound
HTTP requests to the auth endpoint. The broker cannot reach
endpoints within your VPC directly."
```

이는 설정 오류나 버그가 아닙니다. **의도된 아키텍처 결정**입니다.

---

## 3.6 Availability Zone과 멀티 브로커 구성

Amazon MQ는 고가용성을 위해 여러 AZ에 broker를 배포할 수 있습니다.
이 경우 네트워크 구조가 더 복잡해집니다.

```
[멀티 AZ 구성 - Cluster Deployment Mode]

┌──────────────────────────────────────────────────────────┐
│  ap-northeast-2 (서울)                                    │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  AWS 관리 VPC                                     │   │
│  │                                                  │   │
│  │  [Broker Node 1] -- (클러스터링) -- [Broker Node 2]  │
│  │   AZ-a에 있음              AZ-b에 있음             │   │
│  │   AZ-c에 있음              (3개 노드)              │   │
│  └──────────┬───────────────────────────┬───────────┘   │
│             │                           │               │
│          ENI-1                       ENI-2              │
│             │                           │               │
│  ┌──────────┴───────────────────────────┴───────────┐   │
│  │  Customer VPC                                     │   │
│  │                                                  │   │
│  │  AZ-a Subnet        AZ-b Subnet                  │   │
│  │  ENI: 10.0.1.50     ENI: 10.0.2.50               │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘

Auth HTTP 콜백은 활성 Broker Node에서 발생
-> 여러 노드가 있어도 동일하게 인터넷을 통해서만 Auth Server 접근 가능
```

---

## 3.7 실제 문제 재현 시나리오

여러분이 경험한 정확한 상황을 다이어그램으로:

```
[현재 시도하는 구성 (실패)]

RabbitMQ Broker (AWS 관리 VPC)
        |
        | POST /auth/user (HTTP)
        | 목적지: orchestrator-uat.internal (Internal ALB)
        v
        ??? (라우팅 경로 없음)
        |
        v
Internal ALB (10.0.x.x, Customer VPC)    <-- 도달 불가
        |
        v
EKS orchestrator Pod


[실패 원인 요약]
1. AWS 관리 VPC -> Customer VPC로의 라우트가 없음
2. Internal ALB의 보안 그룹이 VPC 내부 IP만 허용
3. AWS 설계 정책상 managed service -> customer VPC 직접 통신 불가
```

---

## 3.8 비교: 가능한 것 vs 불가능한 것

```
[가능한 통신 패턴]

Customer VPC -> Internet Gateway -> 인터넷 (가능)
Customer VPC -> ENI -> Amazon MQ Broker (AMQP 연결, 가능)
Amazon MQ Broker -> Internet Gateway -> 인터넷의 Public IP (가능)
Amazon MQ Broker -> Internet Gateway -> Internet-facing ALB (가능!)

[불가능한 통신 패턴]

Amazon MQ Broker -> Customer VPC 내 Private IP (불가)
Amazon MQ Broker -> Internal ALB (불가)
Amazon MQ Broker -> EKS Pod IP (불가)
Amazon MQ Broker -> Customer VPC NAT Gateway (불가)
```

**핵심 규칙**: Amazon MQ broker가 시작하는 아웃바운드 트래픽은
**반드시 공개 인터넷**을 통해서만 목적지에 도달할 수 있습니다.

---

## 3.9 다른 AWS Managed Service와의 비교

이 제약은 Amazon MQ만의 것이 아닙니다. 다른 Managed Service도 동일합니다.

```
[AWS Managed Service 공통 패턴]

서비스                  | Managed 위치    | 고객 VPC 접근
------------------------|-----------------|----------------
Amazon MQ               | AWS VPC         | ENI를 통한 인바운드만
Amazon ElastiCache      | AWS VPC         | ENI를 통한 인바운드만
Amazon RDS              | AWS VPC         | ENI를 통한 인바운드만
Amazon OpenSearch       | AWS VPC         | ENI를 통한 인바운드만
AWS Lambda (VPC 없음)   | AWS 인프라       | 아웃바운드: 인터넷 or VPC

[예외: VPC 연결 서비스]
AWS Lambda (VPC 내)     | Customer VPC    | VPC 내부 통신 가능
Amazon ECS (Fargate)    | AWS 인프라       | ENI 방식 (Lambda와 유사)
```

---

## 3.10 해결의 실마리

이 제약을 이해했다면, 해결책의 방향도 명확해집니다:

```
[해결책의 방향]

제약: broker는 인터넷을 통해서만 나갈 수 있다
      -> Auth Server를 인터넷에서 접근 가능하게 만들어야 한다

그런데 제약: 오피스 IP + SASE VPN만 허용하는 Internal ALB를 유지해야 한다
            -> orchestrator 자체를 인터넷에 노출시킬 수 없다

해결책:
  Option 1: Auth 전용 Internet-facing ALB를 별도 생성
  Option 2: 얇은 Auth Proxy를 Internet-facing으로 만들고, 내부로 전달

이 두 가지 패턴을 다음 모듈에서 상세히 다룹니다.
```

---

## 3.11 VPC 피어링으로는 해결이 되나?

종종 나오는 질문입니다. VPC 피어링을 설정하면 되지 않을까요?

```
[VPC 피어링 시도]

Customer VPC <--(VPC Peering)--> ???

문제:
  Amazon MQ가 사용하는 AWS 관리 VPC는
  고객이 VPC 피어링을 설정할 수 없습니다.
  해당 VPC ID 자체를 고객이 알 수 없고,
  피어링 요청을 보낼 방법이 없습니다.

AWS PrivateLink는?
  Amazon MQ는 현재 PrivateLink를 통한
  auth HTTP 콜백을 지원하지 않습니다.
  
결론: VPC 피어링, PrivateLink 모두 이 문제의 해결책이 되지 않습니다.
```

---

## 3.12 Security Group 실험으로 이해하기

이 제약을 직접 확인하는 방법:

```bash
# Amazon MQ broker의 ENI에 연결된 보안 그룹 확인
aws ec2 describe-network-interfaces \
  --filters "Name=description,Values=*AmazonMQ*" \
  --query 'NetworkInterfaces[*].{
    ID: NetworkInterfaceId,
    PrivateIP: PrivateIpAddress,
    SubnetId: SubnetId,
    SecurityGroups: Groups[*].GroupId
  }'

# 위 명령으로 ENI를 찾은 후, 해당 ENI의 아웃바운드 트래픽 소스 IP 확인
# (실제로는 VPC Flow Logs를 활성화해야 확인 가능)
```

```
[VPC Flow Logs 분석]

Auth HTTP 요청 발생 시 Flow Log 예시:

실제로 확인되는 것:
  소스 IP: AWS 관리 VPC의 IP (고객 입장에서 모르는 IP)
  목적지: Internal ALB IP (10.0.x.x)
  결과: REJECT (라우팅 경로 없음)

인터넷을 통할 때:
  소스 IP: Amazon MQ의 아웃바운드 퍼블릭 IP (NAT IP)
  목적지: Internet-facing ALB의 공개 IP
  결과: ACCEPT (가능!)
```

---

## 3.13 실습 과제

### 과제 3-1: 네트워크 구조 그리기

종이 또는 draw.io에서 다음 컴포넌트의 네트워크 관계도를 직접 그려보세요:
- AWS 관리 VPC (Amazon MQ)
- Customer VPC
- ENI
- Internet Gateway
- Internal ALB
- Internet-facing ALB
- EKS 클러스터

화살표로 "가능한 통신"과 "불가능한 통신"을 표시하세요.

### 과제 3-2: AWS CLI로 Amazon MQ ENI 확인

실제 Amazon MQ broker가 있는 환경이라면:

```bash
# Broker 정보 확인
aws mq describe-broker --broker-id YOUR_BROKER_ID \
  --query 'BrokerInstances[*].{
    IP: IpAddress,
    Endpoints: Endpoints
  }'

# 반환 예시:
# [
#   {
#     "IP": "10.0.1.50",
#     "Endpoints": [
#       "amqps://b-xxx.mq.ap-northeast-2.amazonaws.com:5671"
#     ]
#   }
# ]
```

### 과제 3-3: 개념 이해 확인

다음 중 Amazon MQ broker에서 outbound HTTP 요청이 도달할 수 있는 목적지를 모두 고르세요:

1. `http://10.0.1.100/auth/user` (Customer VPC Private IP)
2. `https://auth.mycompany.com/auth/user` (공개 도메인)
3. `http://internal-alb.ap-northeast-2.elb.amazonaws.com/auth/user` (Internal ALB DNS)
4. `https://internet-facing-alb.ap-northeast-2.elb.amazonaws.com/auth/user` (Internet-facing ALB)
5. `http://localhost:8080/auth/user` (로컬호스트)

---

## 3.14 확인 질문

**Q1**: Amazon MQ broker 프로세스는 어느 VPC에서 실행되나요?
고객 VPC와 같은 VPC인가요?

**Q2**: ENI의 역할은 무엇이며, AMQP 클라이언트는 어느 IP로 연결하나요?

**Q3**: Amazon MQ broker가 Internal ALB로 HTTP 요청을 보낼 수 없는
3가지 기술적 이유를 설명하세요.

**Q4**: VPC 피어링을 설정하면 이 문제가 해결되나요? 왜 그렇거나 그렇지 않은가요?

**Q5**: 공식 문서에서 "HTTP server needs to be accessible over the public internet"
라고 명시하는 이유는 무엇인가요?

---

## 답변 가이드

**A1**: Amazon MQ broker는 **AWS가 관리하는 별도의 VPC**에서 실행됩니다.
고객 VPC가 아닙니다. 고객 VPC와는 ENI를 통해 연결됩니다.

**A2**: ENI는 AWS 관리 VPC의 broker 프로세스를 고객 VPC의 서브넷에
가상 네트워크 인터페이스로 노출시킵니다. AMQP 클라이언트는
ENI에 할당된 Private IP (예: 10.0.1.50) 또는 이에 연결된 DNS 이름으로 연결합니다.

**A3**:
1. 네트워크 라우팅: AWS 관리 VPC에서 고객 VPC의 CIDR로 향하는 라우트가 없습니다.
2. 보안 그룹: Internal ALB의 보안 그룹이 고객 VPC 내부 IP만 허용합니다.
3. AWS 설계 정책: Managed service가 고객 VPC 내부로 직접 outbound 연결을 시작하는 것은 지원되지 않습니다.

**A4**: 해결되지 않습니다. VPC 피어링은 두 VPC ID를 알아야 설정할 수 있습니다.
Amazon MQ가 사용하는 AWS 관리 VPC의 ID는 고객에게 공개되지 않으며,
고객이 그 VPC에 피어링 요청을 보낼 방법이 없습니다.

**A5**: AWS 관리 VPC에서 실행되는 broker가 outbound 트래픽을 보낼 수 있는 경로는
AWS 관리 VPC의 인터넷 게이트웨이를 통한 공개 인터넷뿐입니다.
고객 VPC 내부로의 직접 경로가 없기 때문에 공개 인터넷을 통해 접근 가능한
서버만 auth callback 대상이 될 수 있습니다.

---

## 다음 모듈

이제 왜 이 문제가 발생하는지 정확히 이해했습니다.
다음 모듈에서는 이 제약 하에서 보안을 유지하면서 목표를 달성하는
두 가지 아키텍처 패턴을 설계합니다.

[-> 모듈 4: 해결 설계 패턴](./04_solution_patterns.md)
