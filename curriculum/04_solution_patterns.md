# 모듈 4: 해결 설계 패턴

## 학습 목표

- Amazon MQ 네트워크 제약 하에서 동작하는 두 가지 아키텍처 패턴을 이해한다
- 각 패턴의 장단점을 비교할 수 있다
- 상황에 맞는 패턴을 선택할 수 있다
- 보안 강화 방법 (WAF, mTLS, ACM)을 이해한다

---

## 4.1 문제 재정의

현재 상황의 제약 조건을 명확히 정리합니다:

```
[제약 조건]

필수 조건 1: Auth callback URL은 공개 인터넷에서 접근 가능해야 함
             (Amazon MQ 아키텍처 제약)

필수 조건 2: SASE VPN + 오피스 IP만 허용하는 보안 정책 유지
             (Internal ALB 구조 유지)

필수 조건 3: 실제 권한 로직은 EKS의 orchestrator가 처리
             (비즈니스 로직 위치)

[달성 목표]

- vhost/queue 단위 동적 권한 제어
- 보안 강화 (무허가 접근 차단)
- 고가용성 (단일 장애점 없음)
```

---

## 4.2 패턴 A: Auth 전용 Internet-facing ALB + mTLS

### 개념

orchestrator 자체에 인터넷 연결 경로를 직접 열어주는 방식입니다.
단, mTLS (mutual TLS)와 WAF로 보안을 강화합니다.

### 아키텍처 다이어그램

```
[패턴 A 전체 구조]

┌──────────────────────────────────────────────────────────────────┐
│  인터넷                                                           │
│                                                                  │
│  Amazon MQ Broker (AWS 관리 VPC)                                 │
│      |                                                           │
│      | POST /auth/user (HTTPS + mTLS 클라이언트 인증서)           │
│      | Host: auth.mycompany.com                                  │
│      v                                                           │
└──────────────────────────────────────────────────────────────────┘
         |
         v
┌──────────────────────────────────────────────────────────────────┐
│  Customer VPC                                                    │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Internet-facing ALB (auth.mycompany.com)                  │  │
│  │                                                            │  │
│  │  [보안 레이어 1] WAF                                        │  │
│  │    - Amazon MQ 아웃바운드 IP 허용 (알려진 경우)             │  │
│  │    - 비정상 요청 차단 (Rate limiting)                       │  │
│  │    - SQL injection, XSS 차단                               │  │
│  │                                                            │  │
│  │  [보안 레이어 2] Listener 규칙                              │  │
│  │    - HTTPS (443) 만 허용                                    │  │
│  │    - ACM 인증서 (서버 인증서)                               │  │
│  │                                                            │  │
│  │  [보안 레이어 3] mTLS (선택사항)                            │  │
│  │    - 클라이언트 인증서 검증                                  │  │
│  │    - Amazon MQ broker 인증서만 허용                         │  │
│  └───────────────────────────────┬───────────────────────────┘  │
│                                  │                              │
│                        대상 그룹 (Target Group)                  │
│                                  │                              │
│  ┌───────────────────────────────▼───────────────────────────┐  │
│  │  EKS Node (orchestrator Pod)                               │  │
│  │                                                            │  │
│  │  /auth/user    -> 사용자 인증 로직                          │  │
│  │  /auth/vhost   -> vhost 권한 로직                           │  │
│  │  /auth/resource -> resource 권한 로직                       │  │
│  │  /auth/topic   -> topic 권한 로직                           │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 패턴 A 상세: mTLS 설정

mTLS는 서버와 클라이언트 모두 인증서로 서로를 인증하는 방식입니다.

```
[mTLS 인증서 구조]

CA (Certificate Authority) - 여러분이 운영하는 Private CA
    |
    |-- 서버 인증서 (ALB에 적용)
    |   발급 대상: auth.mycompany.com
    |
    |-- 클라이언트 인증서 (Amazon MQ broker에 적용)
        발급 대상: amazon-mq-broker

[mTLS 핸드셰이크 흐름]

1. Amazon MQ broker가 ALB에 연결 시도
2. ALB: "내 서버 인증서를 보여줄게요" (auth.mycompany.com)
3. Broker: "CA가 서명한 진짜 인증서네요. 내 클라이언트 인증서를 보여줄게요"
4. ALB: "CA가 서명한 진짜 broker 인증서네요. 연결 허용"

공격자가 /auth/user 에 요청을 보내면:
3. 공격자: "나는... 클라이언트 인증서가 없어요"
4. ALB: "연결 거부" (인증서 없으면 접근 불가)
```

### Amazon MQ에서 mTLS 클라이언트 인증서 설정

```
[Amazon MQ 설정 파일 (rabbitmq.conf)]

auth_http.ssl_options.verify = verify_peer
auth_http.ssl_options.certfile = /path/to/client.crt
auth_http.ssl_options.keyfile  = /path/to/client.key
auth_http.ssl_options.cacertfile = /path/to/ca.crt
```

> Amazon MQ에서 mTLS 클라이언트 인증서를 broker에 적용하는 것은
> ACM Private CA를 통해 지원됩니다. 자세한 내용은 모듈 6에서 다룹니다.

### 패턴 A 장점

```
+ 구조가 단순: ALB 1개만 추가하면 됨
+ 지연시간 최소: broker -> ALB -> orchestrator (중간 단계 없음)
+ 코드 변경 없음: orchestrator에 /auth/* 엔드포인트만 추가
+ 비용 효율: 추가 컴포넌트 최소
```

### 패턴 A 단점

```
- orchestrator가 인터넷에 직접 노출됨
  -> WAF, mTLS로 보완 가능하지만, "노출" 자체가 불안할 수 있음

- orchestrator의 /auth/* 엔드포인트가 인터넷에서 보임
  -> 비즈니스 로직이 인터넷 공격 대상이 됨

- Amazon MQ의 아웃바운드 IP가 고정되지 않을 수 있음
  -> WAF IP 허용 규칙 유지 관리 필요
```

---

## 4.3 패턴 B: Thin Auth Proxy (Internet-facing) → Internal Orchestrator

### 개념

인터넷에 노출되는 것은 "아주 단순한 프록시" 하나만 두고,
실제 비즈니스 로직은 Internal ALB 뒤의 orchestrator에 그대로 유지합니다.

비유: 회사 정문에 간단한 신원 확인 초소를 두고,
실제 업무는 건물 내부에서 처리하는 것과 같습니다.

### 아키텍처 다이어그램

```
[패턴 B 전체 구조]

Amazon MQ Broker (AWS 관리 VPC)
        |
        | POST /auth/user (HTTPS)
        v
인터넷
        |
        v
┌──────────────────────────────────────────────────────────────────┐
│  Customer VPC                                                    │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Internet-facing ALB (auth-proxy.mycompany.com)           │   │
│  │  + WAF                                                    │   │
│  └──────────────────────────────┬─────────────────────────── ┘   │
│                                 │                                │
│  ┌──────────────────────────────▼──────────────────────────┐    │
│  │  Auth Proxy (EKS Pod - Thin Layer)                       │    │
│  │                                                          │    │
│  │  역할: 매우 단순한 HTTP 프록시                             │    │
│  │  코드 100줄 이내                                          │    │
│  │                                                          │    │
│  │  수행하는 일:                                             │    │
│  │  1. 요청 수신 (/auth/user, /auth/vhost, ...)              │    │
│  │  2. 간단한 유효성 검사 (파라미터 존재 여부)                │    │
│  │  3. 내부 orchestrator로 그대로 전달                        │    │
│  │  4. 응답을 그대로 RabbitMQ에 반환                          │    │
│  └──────────────────────────────┬───────────────────────────┘    │
│                                 │                                │
│                                 | VPC 내부 통신                   │
│                                 v                                │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Internal ALB (orchestrator-uat)                          │   │
│  │  [SASE VPN + 오피스 IP 허용 유지]                         │   │
│  └──────────────────────────────┬─────────────────────────── ┘   │
│                                 │                                │
│  ┌──────────────────────────────▼──────────────────────────┐    │
│  │  EKS orchestrator Pod (기존 그대로)                       │    │
│  │  /auth/user, /auth/vhost, /auth/resource, /auth/topic    │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

### 패턴 B 상세: Auth Proxy 구현

Auth Proxy는 최대한 단순하게 유지합니다. 비즈니스 로직은 없어야 합니다.

```go
// auth_proxy.go (Go 구현 예시 - 100줄 이내)

package main

import (
    "io"
    "log"
    "net/http"
    "os"
)

var internalOrchestratorURL = os.Getenv("INTERNAL_ORCHESTRATOR_URL")

func proxyHandler(w http.ResponseWriter, r *http.Request) {
    // 1. 내부 URL 구성
    targetURL := internalOrchestratorURL + r.URL.Path
    
    // 2. 요청 그대로 전달
    proxyReq, err := http.NewRequest(r.Method, targetURL, r.Body)
    if err != nil {
        http.Error(w, "proxy error", http.StatusInternalServerError)
        return
    }
    proxyReq.Header = r.Header.Clone()
    
    // 3. 내부 orchestrator 호출
    client := &http.Client{}
    resp, err := client.Do(proxyReq)
    if err != nil {
        // 내부 서버 오류 -> deny 반환 (Fail-closed)
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("deny"))
        return
    }
    defer resp.Body.Close()
    
    // 4. 응답 그대로 반환
    w.WriteHeader(resp.StatusCode)
    io.Copy(w, resp.Body)
}

func main() {
    http.HandleFunc("/auth/", proxyHandler)
    log.Println("Auth proxy listening on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 패턴 B 보안 강화: Proxy에서 추가 검증

Proxy 계층에서 가벼운 검증을 추가할 수 있습니다:

```go
func proxyHandler(w http.ResponseWriter, r *http.Request) {
    // 경로 화이트리스트 검증
    allowed := map[string]bool{
        "/auth/user":     true,
        "/auth/vhost":    true,
        "/auth/resource": true,
        "/auth/topic":    true,
    }
    if !allowed[r.URL.Path] {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("deny"))
        return
    }
    
    // 메서드 검증 (POST만 허용)
    if r.Method != http.MethodPost {
        w.WriteHeader(http.StatusMethodNotAllowed)
        return
    }
    
    // Content-Type 검증
    if r.Header.Get("Content-Type") != "application/x-www-form-urlencoded" {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("deny"))
        return
    }
    
    // ... 내부 전달 로직
}
```

### 패턴 B 장점

```
+ orchestrator가 인터넷에 직접 노출되지 않음
  -> 비즈니스 로직의 공격 표면 최소화

+ 기존 Internal ALB 보안 정책 완전히 유지
  -> orchestrator-uat의 SASE VPN/오피스 IP 규칙 그대로

+ 책임 분리 명확:
  Auth Proxy = 인터넷 경계, 단순 전달
  Orchestrator = 실제 권한 결정

+ 미래 확장성:
  Proxy에서 rate limiting, 로깅, 토큰 검증 등 추가 가능
```

### 패턴 B 단점

```
- 추가 컴포넌트: Proxy Pod + Internet-facing ALB 추가 운영 필요

- 지연시간 증가: broker -> Proxy -> Internal ALB -> orchestrator
  (hop이 하나 더 생김, 일반적으로 1-5ms 추가)

- 장애 지점 증가: Proxy가 단일 장애점이 될 수 있음
  (단, EKS HPA/PDB로 고가용성 확보 가능)

- Proxy 코드 유지보수 필요 (아주 작지만 존재함)
```

---

## 4.4 두 패턴 비교표

| 항목 | 패턴 A (Direct Internet-facing ALB) | 패턴 B (Thin Auth Proxy) |
|------|--------------------------------------|--------------------------|
| 구조 복잡도 | 낮음 | 중간 |
| 추가 컴포넌트 | ALB 1개 | ALB 1개 + Proxy Pod |
| orchestrator 노출 | 인터넷 직접 노출 | 노출 없음 (내부 유지) |
| 기존 보안 정책 | 변경 필요 | 완전 유지 |
| 지연시간 | 낮음 | 약간 높음 (1-5ms) |
| 비용 | 낮음 | 약간 높음 |
| 보안 강화 방법 | WAF + mTLS 필수 | WAF 필수, mTLS 선택 |
| 코드 변경 | orchestrator에 /auth/* 추가 | Proxy 코드 작성 |
| 권장 상황 | 빠른 구현, 보안 팀 승인 있음 | 보안 정책 엄격, 단계적 구현 |

---

## 4.5 보안 고려사항 상세

### WAF (Web Application Firewall) 설정

두 패턴 모두 Internet-facing ALB 앞에 WAF를 설정해야 합니다.

```
[WAF 규칙 레이어]

규칙 그룹 1: IP 기반 제어
┌─────────────────────────────────────────────────────┐
│ IPSet: amazon-mq-outbound-ips                        │
│                                                     │
│ 방법 1: Amazon MQ 아웃바운드 IP가 고정인 경우         │
│   -> 해당 IP만 허용 (최고 보안)                       │
│                                                     │
│ 방법 2: IP를 알 수 없는 경우 (일반적)                │
│   -> 한국 IP만 허용 (지리 기반 필터링)                │
│   -> Rate Limiting: IP당 분당 1000 요청              │
└─────────────────────────────────────────────────────┘

규칙 그룹 2: AWS 관리 규칙
┌─────────────────────────────────────────────────────┐
│ AWSManagedRulesCommonRuleSet                         │
│   - SQL Injection 차단                               │
│   - XSS 차단                                         │
│   - 알려진 악성 패턴 차단                             │
│                                                     │
│ AWSManagedRulesKnownBadInputsRuleSet                │
│   - 알려진 악성 입력 패턴 차단                        │
└─────────────────────────────────────────────────────┘

규칙 그룹 3: 커스텀 규칙
┌─────────────────────────────────────────────────────┐
│ 허용 URI 패턴: /auth/user, /auth/vhost,              │
│               /auth/resource, /auth/topic 만 허용    │
│                                                     │
│ 허용 메서드: POST 만 허용                             │
│ Content-Type: application/x-www-form-urlencoded 만  │
└─────────────────────────────────────────────────────┘
```

### ACM (AWS Certificate Manager) 인증서

```
[인증서 구조]

공개 인증서 (서버 인증서):
  발급: ACM Public CA 또는 Let's Encrypt
  도메인: auth.mycompany.com
  용도: ALB Listener에 적용
  갱신: ACM이 자동 갱신

Private 인증서 (mTLS 클라이언트 인증서):
  발급: ACM Private CA
  대상: Amazon MQ broker
  용도: broker가 ALB에 연결 시 클라이언트 인증서로 제시
  갱신: 수동 또는 자동화 스크립트 필요

[ACM Private CA 구성]

ACM Private CA
    |
    |-- 서버 인증서 (ALB용)
    |   CN: auth.mycompany.com
    |
    |-- 클라이언트 인증서 (Broker용)
        CN: amazon-mq-broker-prod
        SAN: amazon-mq-broker-prod.internal
```

### Rate Limiting 전략

```
[Rate Limiting 설정]

WAF Rate-based Rule:
  - 기준: 5분 내 2000 요청 초과 시 IP 차단
  - 범위: URI /auth/* 에만 적용
  - 예외: Amazon MQ의 알려진 IP (있는 경우)

ALB 설정:
  - Connection Timeout: 5초 (빠른 실패)
  - Idle Timeout: 30초

Orchestrator 설정:
  - 요청 처리 timeout: 3초 이내 응답
  - HPA: CPU 70% 이상 시 자동 스케일아웃
```

---

## 4.6 의사결정 가이드

```
[패턴 선택 플로우차트]

START
  |
  v
보안 팀이 orchestrator의 인터넷 직접 노출에
동의하는가?
  |
  YES ──────────────────────────> 패턴 A 고려
  |                                   |
  NO                                  | WAF + mTLS 강화 가능한가?
  |                                   |
  v                              YES: 패턴 A 선택
빠른 구현이 최우선인가?            NO: 패턴 B 고려
  |
  YES -> 패턴 A (단, 보안 팀 승인 필수)
  |
  NO
  |
  v
기존 Internal ALB 보안 정책을
완전히 유지해야 하는가?
  |
  YES -> 패턴 B 선택
  |
  NO -> 패턴 A 또는 B 모두 가능
       -> 구현 단순성 기준으로 패턴 A 선택
```

### 상황별 권장사항

| 상황 | 권장 패턴 | 이유 |
|------|-----------|------|
| 보안 감사/컴플라이언스 엄격 | 패턴 B | orchestrator 비노출 |
| 빠른 POC 구현 | 패턴 A | 구조 단순 |
| 팀 Go/Python 역량 있음 | 패턴 B | Proxy 직접 구현 |
| 비용 최소화 | 패턴 A | 컴포넌트 적음 |
| 미래 확장성 고려 | 패턴 B | 책임 분리 명확 |
| 현재 상황 (SASE VPN 정책) | 패턴 B | Internal ALB 정책 유지 |

---

## 4.7 혼합 패턴: 두 패턴의 장점 결합

실무에서는 두 패턴을 결합하기도 합니다.

```
[혼합 패턴]

Amazon MQ Broker
        |
        v
Internet-facing ALB (auth.mycompany.com)
+ WAF
+ ACM Public Certificate
        |
        v
Auth Lambda (AWS Lambda Function URL 또는 API Gateway)
- 매우 단순한 로직
- Amazon MQ broker 클라이언트 인증서 검증 (mTLS)
- 요청 유효성 검사
- 내부 orchestrator로 HTTP 요청 (VPC Lambda)
        |
        | (VPC 내부 통신)
        v
Internal ALB (orchestrator-uat)
+ SASE VPN 허용 정책 유지
        |
        v
EKS orchestrator

[혼합 패턴의 특징]

장점:
  - Auth Proxy Pod 운영 불필요 (Lambda가 자동 스케일)
  - Cold start 이슈 있으나 auth 빈도가 높으면 항상 warm
  - VPC Lambda는 VPC 내부 통신 가능

단점:
  - Lambda 콜드스타트 (첫 연결 시 300-500ms 지연)
  - Lambda URL 또는 API Gateway 비용 추가
  - Lambda 코드 관리 필요
```

---

## 4.8 실습 과제

### 과제 4-1: 아키텍처 설계 연습

다음 요구사항을 가진 회사의 아키텍처를 설계해보세요:

**요구사항**:
- 금융 서비스 회사, 보안 감사 대상
- orchestrator에 고객 데이터 처리 로직 포함
- 인터넷 노출 최소화 원칙
- Auth callback 응답시간 100ms 이내
- 월 Auth 요청 예상: 1,000만 건

1. 어떤 패턴을 선택하겠습니까? 이유를 설명하세요.
2. WAF 규칙을 어떻게 설정하겠습니까?
3. 고가용성을 위해 어떤 추가 설정이 필요합니까?

### 과제 4-2: WAF Terraform 코드 작성

다음 WAF 설정을 Terraform 코드로 작성해보세요:
- /auth/* 경로만 허용
- POST 메서드만 허용
- IP당 분당 1000 요청 Rate Limit
- AWS 기본 관리형 규칙 적용

```hcl
# waf.tf (작성 대상)
resource "aws_wafv2_web_acl" "auth_proxy" {
  name        = "auth-proxy-waf"
  description = "WAF for RabbitMQ Auth Proxy"
  scope       = "REGIONAL"

  default_action {
    # allow? block?
  }

  # 여기에 규칙 추가...
}
```

### 과제 4-3: 보안 위협 모델링

두 패턴에 대해 다음 공격 시나리오에서 어떻게 방어되는지 분석하세요:

1. 공격자가 /auth/user 에 brute force 시도
2. 공격자가 /auth/resource 에 SQL injection 시도
3. 경쟁사가 /auth/user 를 지속적으로 호출하여 서비스 부하 발생
4. 내부 직원이 auth proxy를 통해 orchestrator를 직접 호출 시도

---

## 4.9 최종 권장 아키텍처 (현재 상황 기준)

현재 상황 (SASE VPN + 오피스 IP만 허용하는 Internal ALB 구조 유지 필요)에 대한
최종 권장 아키텍처:

```
[권장: 패턴 B + WAF + mTLS 강화]

Amazon MQ Broker
    |
    | HTTPS + mTLS (클라이언트 인증서)
    v
Route 53: auth-proxy.mycompany.com
    |
    v
Internet-facing ALB
    |-- WAF (IP Geo filtering, Rate limit, AWS Managed Rules)
    |-- ACM Public Certificate (서버 인증서)
    |-- mTLS Listener (클라이언트 인증서 검증)
    |
    v
Auth Proxy Pod (EKS)
    |-- Deployment replicas: 2 이상
    |-- HPA: CPU 50% 이상 시 스케일아웃
    |-- PDB: 최소 1개 항상 유지
    |
    | VPC 내부 통신 (HTTP)
    v
Internal ALB (orchestrator-uat)
    |-- 기존 SASE VPN + 오피스 IP 허용 규칙 유지
    |-- Auth Proxy Pod의 IP도 허용 규칙에 추가 필요
    |
    v
EKS orchestrator Pod
    |-- /auth/user, /auth/vhost, /auth/resource, /auth/topic
    |-- 실제 비즈니스 권한 로직
```

**Internal ALB 보안 그룹 업데이트 필요 사항**:
```
기존 규칙 (유지):
  443 포트: SASE VPN IP 대역 허용
  443 포트: 오피스 IP 허용

추가 규칙:
  8080 포트: Auth Proxy Pod의 EKS Node IP 대역 허용
  또는
  8080 포트: Auth Proxy Pod가 속한 Security Group 허용
```

---

## 4.10 확인 질문

**Q1**: 패턴 A와 패턴 B의 가장 중요한 차이점은 무엇인가요?

**Q2**: mTLS가 없는 패턴 A에서 인터넷의 누군가가 /auth/user를 호출하면
어떤 일이 발생하나요? 이를 방지하려면 어떻게 해야 하나요?

**Q3**: 패턴 B에서 Auth Proxy가 다운되면 어떤 일이 발생하나요?
이를 방지하기 위한 EKS 설정은 무엇인가요?

**Q4**: Internal ALB에 Auth Proxy Pod의 접근을 허용하면 기존 SASE VPN 정책이
약화되는 것 아닌가요? 어떻게 생각하세요?

**Q5**: 현재 orchestrator가 이미 /auth/* 엔드포인트를 구현하고 있다면,
패턴 B를 적용할 때 orchestrator 코드를 수정할 필요가 있나요?

---

## 답변 가이드

**A1**: 패턴 A는 orchestrator 자체가 인터넷에 직접 노출됩니다.
패턴 B는 단순한 Proxy만 인터넷에 노출되고 orchestrator는 VPC 내부에 유지됩니다.

**A2**: mTLS 없이는 인터넷의 누구든 /auth/user를 호출할 수 있습니다.
WAF Rate Limiting으로 빈도를 제한하고, WAF IP 규칙으로 알려진 IP만 허용하거나,
mTLS를 반드시 설정하여 유효한 클라이언트 인증서 없이는 연결 자체를 차단해야 합니다.

**A3**: Auth Proxy Pod가 다운되면 Amazon MQ broker의 auth callback이 실패하고
모든 새 연결이 거부됩니다. (Fail-closed) 이를 방지하기 위해:
EKS Deployment의 replicas를 최소 2로 설정, PodDisruptionBudget으로 최소 1개 보장,
HPA로 부하 증가 시 자동 스케일아웃을 설정합니다.

**A4**: 약화되는 것이 아니라 "범위가 확장"되는 것입니다.
SASE VPN + 오피스 IP 규칙은 기존대로 유지하면서,
Auth Proxy Pod의 IP(또는 Security Group)만 추가됩니다.
Auth Proxy는 /auth/* 경로만 처리하도록 제한되어 있어 위험이 최소화됩니다.

**A5**: 패턴 B에서 orchestrator는 코드 변경이 필요하지 않습니다.
이미 구현된 /auth/* 엔드포인트를 그대로 사용합니다.
단, Internal ALB의 보안 그룹에 Auth Proxy의 접근을 허용하는 규칙만 추가하면 됩니다.

---

## 다음 모듈

다음 모듈에서는 Docker Compose를 사용하여 로컬 환경에서 이 전체 플로우를
직접 테스트해봅니다. 이론을 실제로 확인하는 단계입니다.

[-> 모듈 5: 단계별 실습 가이드](./05_hands_on_lab.md)
