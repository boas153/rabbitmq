# 모듈 6: Amazon MQ 실제 적용

## 학습 목표

- Terraform으로 Internet-facing Auth Proxy 인프라를 프로비저닝할 수 있다
- Amazon MQ broker에 auth_http 설정을 적용하는 방법을 이해한다
- IAM 권한, ACM 인증서, EKS Ingress 설정을 완료할 수 있다
- 전체 배포 체크리스트를 따라 프로덕션 환경에 배포할 수 있다

---

## 6.1 전체 배포 아키텍처

```
[최종 배포 아키텍처 - 패턴 B 기준]

┌─────────────────────────────────────────────────────────────────────┐
│  ap-northeast-2 (서울)                                               │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  AWS 관리 VPC (Amazon MQ)                                     │   │
│  │                                                              │   │
│  │  RabbitMQ Broker                                             │   │
│  │  Configuration: auth_http 활성화                              │   │
│  │  auth_http.user_path = https://auth-proxy.example.com/auth/user│  │
│  └──────────────────────────────┬─────────────────────────────── ┘   │
│                                 │ HTTPS (공개 인터넷)                │
│                                 v                                   │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Customer VPC (10.0.0.0/16)                                   │   │
│  │                                                              │   │
│  │  ┌────────────────────────────────────────────────────────┐  │   │
│  │  │  Internet-facing ALB                                    │  │   │
│  │  │  DNS: auth-proxy.example.com                            │  │   │
│  │  │  WAF: Rate limit + Geo + Managed Rules                  │  │   │
│  │  │  ACM: *.example.com 인증서                              │  │   │
│  │  └──────────────────────────┬─────────────────────────────┘  │   │
│  │                             │                                │   │
│  │  ┌──────────────────────────▼─────────────────────────────┐  │   │
│  │  │  Auth Proxy Pod (EKS)                                    │  │   │
│  │  │  Namespace: rabbitmq-auth                                │  │   │
│  │  │  Replicas: 2                                             │  │   │
│  │  │  HPA: 2~10                                               │  │   │
│  │  └──────────────────────────┬─────────────────────────────┘  │   │
│  │                             │ VPC 내부 HTTP                  │   │
│  │  ┌──────────────────────────▼─────────────────────────────┐  │   │
│  │  │  Internal ALB (orchestrator-uat)                         │  │   │
│  │  │  보안 그룹: SASE VPN + 오피스 IP + Auth Proxy SG         │  │   │
│  │  └──────────────────────────┬─────────────────────────────┘  │   │
│  │                             │                                │   │
│  │  ┌──────────────────────────▼─────────────────────────────┐  │   │
│  │  │  EKS orchestrator Pod                                    │  │   │
│  │  └────────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 6.2 Terraform 인프라 코드

### 디렉토리 구조

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── modules/
│   ├── waf/
│   │   ├── main.tf
│   │   └── variables.tf
│   └── alb/
│       ├── main.tf
│       └── variables.tf
└── environments/
    ├── prod/
    │   ├── main.tf
    │   └── terraform.tfvars
    └── uat/
        ├── main.tf
        └── terraform.tfvars
```

### variables.tf

```hcl
# terraform/variables.tf

variable "aws_region" {
  description = "AWS 리전"
  type        = string
  default     = "ap-northeast-2"
}

variable "environment" {
  description = "환경 (prod, uat, dev)"
  type        = string
}

variable "vpc_id" {
  description = "Customer VPC ID"
  type        = string
}

variable "public_subnet_ids" {
  description = "Internet-facing ALB용 퍼블릭 서브넷 ID 목록"
  type        = list(string)
}

variable "private_subnet_ids" {
  description = "EKS Worker Node용 프라이빗 서브넷 ID 목록"
  type        = list(string)
}

variable "auth_proxy_domain" {
  description = "Auth Proxy 도메인 (예: auth-proxy.example.com)"
  type        = string
}

variable "acm_certificate_arn" {
  description = "ACM 인증서 ARN"
  type        = string
}

variable "internal_orchestrator_url" {
  description = "Internal ALB의 orchestrator URL"
  type        = string
  default     = "http://orchestrator-uat.internal"
}

variable "office_ip_ranges" {
  description = "오피스 IP 대역 목록 (WAF 허용 IP)"
  type        = list(string)
  default     = []
}
```

### WAF 모듈

```hcl
# terraform/modules/waf/main.tf

# =============================================
# IP Set: 허용할 IP 범위
# =============================================
resource "aws_wafv2_ip_set" "allowed_ips" {
  count              = length(var.allowed_ip_ranges) > 0 ? 1 : 0
  name               = "${var.name_prefix}-allowed-ips"
  description        = "Auth proxy에 접근 허용된 IP 목록"
  scope              = "REGIONAL"
  ip_address_version = "IPV4"

  addresses = var.allowed_ip_ranges

  tags = var.tags
}

# =============================================
# WAF Web ACL
# =============================================
resource "aws_wafv2_web_acl" "auth_proxy" {
  name        = "${var.name_prefix}-auth-proxy-waf"
  description = "RabbitMQ Auth Proxy WAF"
  scope       = "REGIONAL"

  # 기본 동작: 차단 (화이트리스트 방식)
  default_action {
    allow {}
  }

  # 규칙 1: Rate Limiting
  rule {
    name     = "rate-limit"
    priority = 10

    action {
      block {}
    }

    statement {
      rate_based_statement {
        limit              = 2000   # 5분간 최대 2000 요청
        aggregate_key_type = "IP"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "${var.name_prefix}-rate-limit"
      sampled_requests_enabled   = true
    }
  }

  # 규칙 2: 허용된 URI 경로만 통과
  rule {
    name     = "allow-auth-paths-only"
    priority = 20

    action {
      block {}
    }

    statement {
      not_statement {
        statement {
          regex_pattern_set_reference_statement {
            arn = aws_wafv2_regex_pattern_set.auth_paths.arn
            field_to_match {
              uri_path {}
            }
            text_transformation {
              priority = 0
              type     = "LOWERCASE"
            }
          }
        }
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "${var.name_prefix}-auth-paths"
      sampled_requests_enabled   = true
    }
  }

  # 규칙 3: AWS 관리형 기본 규칙 (SQL injection, XSS 등)
  rule {
    name     = "aws-managed-common-rules"
    priority = 30

    override_action {
      none {}
    }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesCommonRuleSet"
        vendor_name = "AWS"

        # 일부 규칙 비활성화 (application/x-www-form-urlencoded 허용 필요)
        rule_action_override {
          action_to_use {
            allow {}
          }
          name = "SizeRestrictions_BODY"
        }
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "${var.name_prefix}-aws-common-rules"
      sampled_requests_enabled   = true
    }
  }

  # 규칙 4: 알려진 악성 입력 차단
  rule {
    name     = "aws-managed-bad-inputs"
    priority = 40

    override_action {
      none {}
    }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesKnownBadInputsRuleSet"
        vendor_name = "AWS"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "${var.name_prefix}-bad-inputs"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "${var.name_prefix}-auth-proxy-waf"
    sampled_requests_enabled   = true
  }

  tags = var.tags
}

# =============================================
# 허용 URI 패턴
# =============================================
resource "aws_wafv2_regex_pattern_set" "auth_paths" {
  name        = "${var.name_prefix}-auth-paths"
  description = "RabbitMQ auth callback 경로 패턴"
  scope       = "REGIONAL"

  regular_expression {
    regex_string = "^/auth/(user|vhost|resource|topic)$"
  }

  tags = var.tags
}

# =============================================
# WAF를 ALB에 연결
# =============================================
resource "aws_wafv2_web_acl_association" "auth_proxy" {
  resource_arn = var.alb_arn
  web_acl_arn  = aws_wafv2_web_acl.auth_proxy.arn
}
```

### ALB 모듈

```hcl
# terraform/modules/alb/main.tf

# =============================================
# Security Group: Internet-facing ALB
# =============================================
resource "aws_security_group" "auth_proxy_alb" {
  name        = "${var.name_prefix}-auth-proxy-alb-sg"
  description = "Security group for Auth Proxy Internet-facing ALB"
  vpc_id      = var.vpc_id

  ingress {
    description = "HTTPS from anywhere (WAF로 필터링)"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "To Auth Proxy Pod"
    from_port   = 8080
    to_port     = 8080
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
  }

  tags = merge(var.tags, {
    Name = "${var.name_prefix}-auth-proxy-alb-sg"
  })
}

# =============================================
# Security Group: Auth Proxy Pod (EKS)
# =============================================
resource "aws_security_group" "auth_proxy_pod" {
  name        = "${var.name_prefix}-auth-proxy-pod-sg"
  description = "Security group for Auth Proxy EKS Pod"
  vpc_id      = var.vpc_id

  ingress {
    description     = "From Internet-facing ALB"
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.auth_proxy_alb.id]
  }

  egress {
    description = "To Internal Orchestrator ALB (HTTP)"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
  }

  egress {
    description = "To Internal Orchestrator ALB (HTTPS)"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
  }

  tags = merge(var.tags, {
    Name = "${var.name_prefix}-auth-proxy-pod-sg"
  })
}

# =============================================
# Internet-facing ALB
# =============================================
resource "aws_lb" "auth_proxy" {
  name               = "${var.name_prefix}-auth-proxy"
  internal           = false   # Internet-facing!
  load_balancer_type = "application"
  security_groups    = [aws_security_group.auth_proxy_alb.id]
  subnets            = var.public_subnet_ids

  enable_deletion_protection = var.environment == "prod" ? true : false

  access_logs {
    bucket  = var.access_log_bucket
    prefix  = "auth-proxy-alb"
    enabled = true
  }

  tags = merge(var.tags, {
    Name = "${var.name_prefix}-auth-proxy"
  })
}

# =============================================
# Target Group: Auth Proxy Pod
# =============================================
resource "aws_lb_target_group" "auth_proxy" {
  name        = "${var.name_prefix}-auth-proxy-tg"
  port        = 8080
  protocol    = "HTTP"
  vpc_id      = var.vpc_id
  target_type = "ip"   # EKS Pod IP 사용

  health_check {
    enabled             = true
    healthy_threshold   = 2
    unhealthy_threshold = 2
    timeout             = 5
    interval            = 10
    path                = "/health"
    port                = "traffic-port"
    protocol            = "HTTP"
    matcher             = "200"
  }

  deregistration_delay = 30

  tags = var.tags
}

# =============================================
# ALB Listener: HTTPS (443)
# =============================================
resource "aws_lb_listener" "auth_proxy_https" {
  load_balancer_arn = aws_lb.auth_proxy.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.acm_certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.auth_proxy.arn
  }
}

# =============================================
# HTTP -> HTTPS 리다이렉트
# =============================================
resource "aws_lb_listener" "auth_proxy_http_redirect" {
  load_balancer_arn = aws_lb.auth_proxy.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# =============================================
# Outputs
# =============================================
output "alb_arn" {
  value = aws_lb.auth_proxy.arn
}

output "alb_dns_name" {
  value = aws_lb.auth_proxy.dns_name
}

output "target_group_arn" {
  value = aws_lb_target_group.auth_proxy.arn
}

output "auth_proxy_pod_sg_id" {
  value = aws_security_group.auth_proxy_pod.id
}
```

### main.tf (환경 루트)

```hcl
# terraform/environments/prod/main.tf

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket = "my-terraform-state"
    key    = "rabbitmq-auth-proxy/prod/terraform.tfstate"
    region = "ap-northeast-2"
  }
}

provider "aws" {
  region = var.aws_region
}

# =============================================
# ALB 모듈
# =============================================
module "auth_proxy_alb" {
  source = "../../modules/alb"

  name_prefix         = "prod-rabbitmq"
  environment         = "prod"
  vpc_id              = var.vpc_id
  vpc_cidr            = var.vpc_cidr
  public_subnet_ids   = var.public_subnet_ids
  acm_certificate_arn = var.acm_certificate_arn
  access_log_bucket   = var.alb_access_log_bucket

  tags = {
    Environment = "prod"
    Service     = "rabbitmq-auth-proxy"
    ManagedBy   = "terraform"
  }
}

# =============================================
# WAF 모듈
# =============================================
module "auth_proxy_waf" {
  source = "../../modules/waf"

  name_prefix       = "prod-rabbitmq"
  alb_arn           = module.auth_proxy_alb.alb_arn
  allowed_ip_ranges = var.office_ip_ranges

  tags = {
    Environment = "prod"
    Service     = "rabbitmq-auth-proxy"
    ManagedBy   = "terraform"
  }
}

# =============================================
# Route53 레코드 (선택)
# =============================================
data "aws_route53_zone" "main" {
  name = var.hosted_zone_name
}

resource "aws_route53_record" "auth_proxy" {
  zone_id = data.aws_route53_zone.main.zone_id
  name    = var.auth_proxy_domain
  type    = "A"

  alias {
    name                   = module.auth_proxy_alb.alb_dns_name
    zone_id                = "Z35SXDOTRQ7X7K"  # ap-northeast-2 ALB zone ID
    evaluate_target_health = true
  }
}

# =============================================
# Outputs
# =============================================
output "auth_proxy_url" {
  description = "Auth Proxy URL (Amazon MQ 설정에 사용)"
  value       = "https://${var.auth_proxy_domain}"
}

output "auth_proxy_pod_sg_id" {
  description = "Auth Proxy Pod에 할당할 Security Group ID"
  value       = module.auth_proxy_alb.auth_proxy_pod_sg_id
}

output "target_group_arn" {
  description = "EKS TargetGroupBinding에 사용할 Target Group ARN"
  value       = module.auth_proxy_alb.target_group_arn
}
```

---

## 6.3 EKS Auth Proxy 배포 (Kubernetes 매니페스트)

### Namespace 및 RBAC

```yaml
# k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: rabbitmq-auth
  labels:
    app.kubernetes.io/name: rabbitmq-auth-proxy
```

### ConfigMap

```yaml
# k8s/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: auth-proxy-config
  namespace: rabbitmq-auth
data:
  INTERNAL_ORCHESTRATOR_URL: "http://orchestrator-uat.your-namespace.svc.cluster.local"
  LOG_LEVEL: "info"
  PORT: "8080"
```

### Deployment

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-proxy
  namespace: rabbitmq-auth
  labels:
    app: auth-proxy
    version: "1.0.0"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: auth-proxy
  template:
    metadata:
      labels:
        app: auth-proxy
    spec:
      serviceAccountName: auth-proxy
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000

      containers:
        - name: auth-proxy
          image: YOUR_ECR_REPO/auth-proxy:latest
          ports:
            - containerPort: 8080
              name: http
          envFrom:
            - configMapRef:
                name: auth-proxy-config

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"

          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 2

          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
```

### Service

```yaml
# k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-proxy
  namespace: rabbitmq-auth
  labels:
    app: auth-proxy
spec:
  type: ClusterIP
  selector:
    app: auth-proxy
  ports:
    - name: http
      port: 8080
      targetPort: 8080
      protocol: TCP
```

### HPA (수평 자동 스케일링)

```yaml
# k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: auth-proxy-hpa
  namespace: rabbitmq-auth
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: auth-proxy
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 70
```

### PodDisruptionBudget

```yaml
# k8s/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: auth-proxy-pdb
  namespace: rabbitmq-auth
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: auth-proxy
```

### AWS Load Balancer Controller - TargetGroupBinding

```yaml
# k8s/target-group-binding.yaml
# AWS Load Balancer Controller를 사용하는 경우
apiVersion: elbv2.k8s.aws/v1beta1
kind: TargetGroupBinding
metadata:
  name: auth-proxy-tgb
  namespace: rabbitmq-auth
spec:
  serviceRef:
    name: auth-proxy
    port: 8080
  targetGroupARN: arn:aws:elasticloadbalancing:ap-northeast-2:ACCOUNT_ID:targetgroup/prod-rabbitmq-auth-proxy-tg/XXXXX
  targetType: ip
```

---

## 6.4 Amazon MQ 설정 적용

### rabbitmq.conf 설정 파일 준비

```ini
# amazon-mq-config/rabbitmq.conf

## =============================================
## Auth Backend 설정
## =============================================

# HTTP backend를 primary로 사용
auth_backends.1 = rabbit_auth_backend_http

# 각 콜백 URL (Terraform output의 auth_proxy_url 사용)
auth_http.http_method   = post
auth_http.user_path     = https://auth-proxy.example.com/auth/user
auth_http.vhost_path    = https://auth-proxy.example.com/auth/vhost
auth_http.resource_path = https://auth-proxy.example.com/auth/resource
auth_http.topic_path    = https://auth-proxy.example.com/auth/topic

## =============================================
## SSL/TLS 설정 (HTTPS 사용 시 필수)
## =============================================
# auth_http.ssl_options.verify     = verify_peer
# auth_http.ssl_options.depth      = 3
# auth_http.ssl_options.cacertfile = /path/to/ca.crt

## =============================================
## 타임아웃 설정
## =============================================
# 요청 타임아웃 (ms): Auth Server가 이 시간 내에 응답해야 함
# 기본값 없음, 시스템 기본 소켓 타임아웃 사용
```

### AWS CLI로 Amazon MQ Configuration 적용

```bash
#!/bin/bash
# deploy-amazon-mq-config.sh

set -euo pipefail

BROKER_ID="${1:-}"
CONFIG_FILE="./amazon-mq-config/rabbitmq.conf"
REGION="ap-northeast-2"

if [ -z "$BROKER_ID" ]; then
    echo "사용법: $0 <broker-id>"
    exit 1
fi

echo "[1/4] 설정 파일 인코딩..."
CONFIG_DATA=$(base64 -i "$CONFIG_FILE")

echo "[2/4] 새 Configuration 버전 생성..."
CONFIG_RESULT=$(aws mq create-configuration \
    --name "auth-http-config-$(date +%Y%m%d%H%M%S)" \
    --engine-type RABBITMQ \
    --engine-version "3.13" \
    --data "$CONFIG_DATA" \
    --region "$REGION" \
    --output json)

CONFIG_ID=$(echo "$CONFIG_RESULT" | jq -r '.Id')
CONFIG_REVISION=$(echo "$CONFIG_RESULT" | jq -r '.LatestRevision.Revision')

echo "[3/4] Configuration ID: $CONFIG_ID, Revision: $CONFIG_REVISION"

echo "[4/4] Broker에 Configuration 적용..."
aws mq update-broker \
    --broker-id "$BROKER_ID" \
    --configuration "{\"id\": \"$CONFIG_ID\", \"revision\": $CONFIG_REVISION}" \
    --region "$REGION"

echo ""
echo "완료! Broker 재시작이 필요합니다."
echo "재시작하려면 다음 명령을 실행하세요:"
echo "  aws mq reboot-broker --broker-id $BROKER_ID --region $REGION"
```

### Terraform으로 Amazon MQ 설정 관리

```hcl
# amazon_mq.tf

# =============================================
# Amazon MQ Configuration
# =============================================
resource "aws_mq_configuration" "rabbitmq_auth_http" {
  name           = "${var.environment}-rabbitmq-auth-http-config"
  description    = "RabbitMQ 설정 - HTTP Auth Backend 활성화"
  engine_type    = "RABBITMQ"
  engine_version = "3.13"

  data = <<-EOT
    auth_backends.1 = rabbit_auth_backend_http
    auth_http.http_method   = post
    auth_http.user_path     = https://${var.auth_proxy_domain}/auth/user
    auth_http.vhost_path    = https://${var.auth_proxy_domain}/auth/vhost
    auth_http.resource_path = https://${var.auth_proxy_domain}/auth/resource
    auth_http.topic_path    = https://${var.auth_proxy_domain}/auth/topic
  EOT

  tags = var.tags
}

# =============================================
# Amazon MQ Broker (기존 broker에 configuration 연결)
# =============================================
resource "aws_mq_broker" "rabbitmq" {
  broker_name    = "${var.environment}-rabbitmq"
  engine_type    = "RABBITMQ"
  engine_version = "3.13"
  host_instance_type = "mq.m5.large"

  deployment_mode = "CLUSTER_MULTI_AZ"

  subnet_ids         = var.private_subnet_ids
  security_groups    = [aws_security_group.rabbitmq.id]

  configuration {
    id       = aws_mq_configuration.rabbitmq_auth_http.id
    revision = aws_mq_configuration.rabbitmq_auth_http.latest_revision
  }

  user {
    username = "admin"
    password = var.rabbitmq_admin_password
    tags     = ["administrator"]
  }

  logs {
    general = true
  }

  maintenance_window_start_time {
    day_of_week = "SUNDAY"
    time_of_day = "03:00"
    time_zone   = "Asia/Seoul"
  }

  auto_minor_version_upgrade = true

  tags = var.tags
}

# =============================================
# Amazon MQ Security Group
# =============================================
resource "aws_security_group" "rabbitmq" {
  name        = "${var.environment}-rabbitmq-sg"
  description = "Security group for Amazon MQ RabbitMQ"
  vpc_id      = var.vpc_id

  ingress {
    description = "AMQPS from EKS"
    from_port   = 5671
    to_port     = 5671
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
  }

  ingress {
    description = "AMQPS Web Console"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = concat(var.office_ip_ranges, var.sase_vpn_ip_ranges)
  }

  egress {
    description = "HTTPS to Auth Proxy (인터넷)"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(var.tags, {
    Name = "${var.environment}-rabbitmq-sg"
  })
}
```

---

## 6.5 IAM 권한 설정

### Amazon MQ 관리용 IAM 정책

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AmazonMQBrokerManagement",
      "Effect": "Allow",
      "Action": [
        "mq:DescribeBroker",
        "mq:UpdateBroker",
        "mq:RebootBroker",
        "mq:ListBrokers"
      ],
      "Resource": "arn:aws:mq:ap-northeast-2:ACCOUNT_ID:broker:*"
    },
    {
      "Sid": "AmazonMQConfigurationManagement",
      "Effect": "Allow",
      "Action": [
        "mq:CreateConfiguration",
        "mq:DescribeConfiguration",
        "mq:DescribeConfigurationRevision",
        "mq:ListConfigurations",
        "mq:UpdateConfiguration"
      ],
      "Resource": "arn:aws:mq:ap-northeast-2:ACCOUNT_ID:configuration:*"
    },
    {
      "Sid": "AmazonMQUserManagement",
      "Effect": "Allow",
      "Action": [
        "mq:CreateUser",
        "mq:DeleteUser",
        "mq:DescribeUser",
        "mq:ListUsers",
        "mq:UpdateUser"
      ],
      "Resource": "arn:aws:mq:ap-northeast-2:ACCOUNT_ID:broker:*"
    }
  ]
}
```

### ACM 인증서 관련 IAM 정책

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ACMCertificateManagement",
      "Effect": "Allow",
      "Action": [
        "acm:RequestCertificate",
        "acm:DescribeCertificate",
        "acm:ListCertificates",
        "acm:GetCertificate",
        "acm:AddTagsToCertificate"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ACMPrivateCACertificate",
      "Effect": "Allow",
      "Action": [
        "acm-pca:IssueCertificate",
        "acm-pca:GetCertificate",
        "acm-pca:DescribeCertificateAuthority"
      ],
      "Resource": "arn:aws:acm-pca:ap-northeast-2:ACCOUNT_ID:certificate-authority/*"
    }
  ]
}
```

---

## 6.6 ACM 인증서 설정

### 공개 인증서 (ALB 서버 인증서)

```bash
# ACM 퍼블릭 인증서 요청 (DNS 검증)
aws acm request-certificate \
  --domain-name "auth-proxy.example.com" \
  --subject-alternative-names "*.example.com" \
  --validation-method DNS \
  --region ap-northeast-2

# 반환된 CertificateArn을 Terraform 변수에 사용
# DNS 검증 레코드를 Route53에 추가해야 함
```

### Terraform으로 ACM 인증서 관리

```hcl
# acm.tf

resource "aws_acm_certificate" "auth_proxy" {
  domain_name       = var.auth_proxy_domain
  validation_method = "DNS"

  subject_alternative_names = [
    "*.${var.root_domain}"
  ]

  lifecycle {
    create_before_destroy = true
  }

  tags = var.tags
}

resource "aws_route53_record" "acm_validation" {
  for_each = {
    for dvo in aws_acm_certificate.auth_proxy.domain_validation_options : dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  allow_overwrite = true
  name            = each.value.name
  records         = [each.value.record]
  ttl             = 60
  type            = each.value.type
  zone_id         = data.aws_route53_zone.main.zone_id
}

resource "aws_acm_certificate_validation" "auth_proxy" {
  certificate_arn         = aws_acm_certificate.auth_proxy.arn
  validation_record_fqdns = [for record in aws_route53_record.acm_validation : record.fqdn]
}
```

---

## 6.7 Internal ALB 보안 그룹 업데이트

Auth Proxy Pod가 Internal Orchestrator ALB에 접근할 수 있도록
기존 Internal ALB의 보안 그룹을 업데이트해야 합니다.

```hcl
# internal_alb_sg_update.tf

# 기존 Internal ALB 보안 그룹에 Auth Proxy 허용 규칙 추가
resource "aws_security_group_rule" "allow_auth_proxy" {
  type                     = "ingress"
  from_port                = 80
  to_port                  = 80
  protocol                 = "tcp"
  source_security_group_id = module.auth_proxy_alb.auth_proxy_pod_sg_id
  security_group_id        = var.internal_orchestrator_alb_sg_id
  description              = "Auth Proxy Pod에서 Orchestrator로의 접근 허용"
}
```

---

## 6.8 배포 체크리스트

배포 전에 다음 항목을 모두 확인하세요.

### 1단계: 사전 준비

```
[ ] AWS 계정 및 권한 확인
    - IAM 권한: mq:*, acm:*, elbv2:*, wafv2:*, route53:*
    - EKS 클러스터 접근 권한 (kubectl)

[ ] 도메인 및 인증서
    - Route53 호스팅 영역 존재 확인
    - ACM 인증서 발급 완료 (또는 발급 예정)
    - 도메인: auth-proxy.example.com

[ ] 네트워크 확인
    - VPC ID 확인
    - Public subnet ID 2개 이상 (멀티 AZ)
    - Private subnet ID (EKS worker node용)

[ ] EKS 클러스터
    - AWS Load Balancer Controller 설치 확인
    - 클러스터 버전 확인 (1.24+)
```

### 2단계: 인프라 프로비저닝

```
[ ] Terraform 초기화
    cd terraform/environments/prod
    terraform init

[ ] 계획 검토
    terraform plan -var-file=terraform.tfvars

[ ] 인프라 배포
    terraform apply -var-file=terraform.tfvars

[ ] 출력값 확인
    terraform output auth_proxy_url
    terraform output auth_proxy_pod_sg_id
    terraform output target_group_arn
```

### 3단계: EKS Auth Proxy 배포

```
[ ] ConfigMap 업데이트
    - INTERNAL_ORCHESTRATOR_URL 올바른 값으로 설정

[ ] Deployment 배포
    kubectl apply -f k8s/namespace.yaml
    kubectl apply -f k8s/configmap.yaml
    kubectl apply -f k8s/deployment.yaml
    kubectl apply -f k8s/service.yaml
    kubectl apply -f k8s/hpa.yaml
    kubectl apply -f k8s/pdb.yaml

[ ] TargetGroupBinding 배포
    kubectl apply -f k8s/target-group-binding.yaml
    (target_group_arn을 Terraform output으로 업데이트 후)

[ ] Pod 상태 확인
    kubectl get pods -n rabbitmq-auth
    # 모든 Pod가 Running 상태여야 함

[ ] 헬스체크 확인
    kubectl describe targetgroupbinding auth-proxy-tgb -n rabbitmq-auth
    # Target Group에 등록된 타겟이 healthy 상태여야 함
```

### 4단계: Auth Proxy 동작 확인

```
[ ] 외부에서 접근 테스트
    curl -s https://auth-proxy.example.com/health
    # 예상: {"status":"ok"}

[ ] /auth/user 엔드포인트 테스트
    curl -s -X POST https://auth-proxy.example.com/auth/user \
      -d "username=testuser&password=testpass&client_ip=1.2.3.4"
    # 예상: allow 또는 deny (비즈니스 로직에 따라)

[ ] WAF 동작 확인
    # 비허용 경로 접근 테스트
    curl -s https://auth-proxy.example.com/invalid/path
    # WAF에서 차단되어야 함

[ ] Rate Limiting 확인
    # 빠른 반복 요청으로 rate limit 동작 확인
```

### 5단계: Amazon MQ 설정 적용

```
[ ] rabbitmq.conf 작성
    - auth_proxy_url 을 실제 URL로 업데이트
    - 모든 4개 엔드포인트 URL 확인

[ ] Configuration 적용
    bash deploy-amazon-mq-config.sh YOUR_BROKER_ID

[ ] Broker 재시작 (maintenance window 고려)
    aws mq reboot-broker --broker-id YOUR_BROKER_ID --region ap-northeast-2

[ ] 재시작 완료 대기 (약 5-15분)
    watch -n 30 'aws mq describe-broker --broker-id YOUR_BROKER_ID \
      --query BrokerState --output text'
    # RUNNING 상태가 될 때까지 대기
```

### 6단계: 통합 테스트

```
[ ] AMQP 연결 테스트
    - 올바른 자격증명으로 연결 성공 확인
    - 잘못된 자격증명으로 연결 실패 확인

[ ] vhost 권한 테스트
    - 허용된 vhost 접근 성공
    - 미허용 vhost 접근 실패

[ ] Queue 작업 테스트
    - 허용된 queue에 메시지 발행 성공
    - 미허용 queue에 메시지 발행 실패

[ ] Auth Server 로그 확인
    kubectl logs -n rabbitmq-auth -l app=auth-proxy --tail=100
    # 예상되는 deny/allow 응답 확인

[ ] Amazon MQ 관리 UI 확인
    - Connections 탭에서 연결 상태 확인
    - Channels 탭에서 채널 상태 확인
```

### 7단계: 모니터링 설정

```
[ ] CloudWatch 알람 설정
    - WAF 차단 건수 급증 알람
    - ALB 5xx 오류율 알람
    - Auth Proxy Pod CPU/Memory 알람
    - Amazon MQ Connection 수 알람

[ ] CloudWatch Dashboard 생성
    - Auth callback 처리 시간
    - allow/deny 비율
    - WAF 차단 현황

[ ] 로그 그룹 설정
    - ALB Access Logs -> S3
    - Auth Proxy 애플리케이션 로그 -> CloudWatch Logs
    - Amazon MQ 브로커 로그 -> CloudWatch Logs
```

---

## 6.9 운영 고려사항

### 인증서 갱신

```
[ACM 자동 갱신]
- ACM Public Certificate: 자동 갱신 (DNS 검증 사용 시)
- ALB에 연결된 인증서는 자동으로 업데이트됨
- 별도 조치 불필요

[만료 알림]
- ACM에서 만료 45일, 30일, 7일 전 이메일 발송
- CloudWatch 이벤트로 자동 알림 설정 권장
```

### Auth Server 장애 대응

```
[장애 감지]
- ALB Health Check 실패 -> 해당 Pod 제외
- PDB 설정으로 최소 1개 Pod 항상 유지
- HPA 설정으로 부하 증가 시 자동 스케일아웃

[RabbitMQ 영향]
- Auth Server 전체 장애 시 -> 새 AMQP 연결 거부 (Fail-closed)
- 기존 연결은 유지됨 (auth는 연결 시점에만 확인)

[복구 절차]
1. kubectl rollout restart deployment/auth-proxy -n rabbitmq-auth
2. 새 이미지 배포: kubectl set image deployment/auth-proxy ...
3. 이전 버전 롤백: kubectl rollout undo deployment/auth-proxy -n rabbitmq-auth
```

### Amazon MQ 설정 변경

```
[설정 변경 절차]
1. rabbitmq.conf 수정
2. aws mq create-configuration (새 버전)
3. aws mq update-broker (새 설정 적용)
4. aws mq reboot-broker (재시작 - maintenance window 고려)

[무중단 설정 변경 (불가)]
- Amazon MQ 설정 변경은 재시작 필요
- maintenance window 설정으로 자동 재시작 스케줄 관리
- 클러스터 모드(CLUSTER_MULTI_AZ)에서는 롤링 재시작 가능
```

---

## 6.10 비용 최적화

```
[주요 비용 항목]

1. Internet-facing ALB
   - 시간당 요금 + LCU (Load Capacity Unit) 요금
   - Auth callback이 많을수록 LCU 증가
   - 예상: 월 $20-50 (일반적인 사용량 기준)

2. WAF
   - Web ACL: $5/월
   - 규칙 그룹: $1/월/규칙그룹
   - 100만 요청당 $0.60
   - 예상: 월 $10-30

3. Auth Proxy Pod (EKS)
   - EKS 워커 노드 비용 (기존 노드 사용 시 추가 없음)
   - Fargate 사용 시: vCPU/GB 시간당 요금

4. Amazon MQ
   - mq.m5.large: 시간당 약 $0.35 (서울 리전)
   - 멀티 AZ (3노드): x3

[비용 절감 방법]

- Auth Proxy를 기존 EKS 워커 노드에 배포 (별도 노드 불필요)
- WAF 규칙 최소화 (필요한 것만)
- 캐시 플러그인으로 Auth callback 횟수 감소
  -> WAF 요청 수 감소 -> 비용 감소
```

---

## 6.11 확인 질문

**Q1**: Terraform에서 `target_type = "ip"`로 설정하는 이유는 무엇인가요?
`instance` 타입과 어떻게 다른가요?

**Q2**: PodDisruptionBudget에서 `minAvailable: 1`을 설정했습니다.
replicas가 2인 상태에서 노드 드레인을 실행하면 어떤 일이 발생하나요?

**Q3**: Amazon MQ 설정 변경 시 `aws mq reboot-broker`가 필요합니다.
이 재시작 동안 기존 AMQP 연결은 어떻게 되나요?

**Q4**: CloudWatch에서 Auth Proxy의 어떤 메트릭을 모니터링해야 할까요?
알람을 어떤 조건으로 설정하겠습니까?

**Q5**: 6개월 후 회사가 다른 권한 시스템(예: OPA - Open Policy Agent)으로
마이그레이션한다면, 현재 아키텍처에서 무엇을 변경해야 하나요?

---

## 답변 가이드

**A1**: `target_type = "ip"`는 ALB가 Pod의 IP를 직접 Target으로 등록합니다.
`instance` 타입은 EC2 인스턴스 ID로 등록하고 NodePort를 통해 트래픽이 라우팅됩니다.
EKS Pod에서는 `ip` 타입이 더 효율적입니다 (Pod 간 직접 통신, 불필요한 홉 제거).

**A2**: `minAvailable: 1`로 최소 1개가 항상 살아있어야 합니다.
replicas=2에서 노드 드레인 시: 1개 Pod를 종료하고 남은 1개가 healthy할 때까지
다음 Pod를 종료하지 않습니다. 즉, 드레인이 완료되기까지 시간이 걸릴 수 있지만
서비스 중단은 없습니다.

**A3**: CLUSTER_MULTI_AZ 모드에서는 롤링 재시작이 이루어집니다.
한 번에 하나의 노드만 재시작되며, 다른 노드들이 트래픽을 계속 처리합니다.
재시작 중인 노드의 기존 연결은 일시적으로 끊어질 수 있으며,
클라이언트는 재연결 로직을 구현해야 합니다.

**A4**: 주요 모니터링 메트릭:
- ALB `HTTPCode_Target_5XX_Count` > 10/분 -> 알람
- ALB `TargetResponseTime` > 1초 평균 -> 알람
- WAF `BlockedRequests` 급증 (전일 대비 300% 이상) -> 알람
- Pod CPU > 80% -> 알람 (HPA 발동 전 경고)
- Amazon MQ `ConnectionCount` = 0 -> 알람

**A5**: 아키텍처 변경 최소화 가능합니다. Auth Proxy는 그대로 유지하고,
orchestrator의 `/auth/*` 엔드포인트가 OPA를 쿼리하도록 변경합니다.
Amazon MQ 설정과 Auth Proxy 코드는 변경 불필요합니다.
이것이 패턴 B의 책임 분리 장점입니다.

---

## 최종 정리

이 커리큘럼을 통해 배운 내용:

```
1. RabbitMQ 인증 기초
   - Authentication vs Authorization
   - Internal Database의 한계
   - 플러그인 체계

2. HTTP Auth Backend
   - 4가지 콜백 엔드포인트
   - 요청/응답 형식
   - 성능 고려사항 (캐시)

3. Amazon MQ 네트워크 제약
   - AWS 관리 VPC vs Customer VPC
   - ENI의 역할
   - Outbound 통신 제약의 기술적 이유

4. 해결 패턴
   - 패턴 A: Direct Internet-facing ALB
   - 패턴 B: Thin Auth Proxy (권장)
   - WAF, mTLS 보안 강화

5. 로컬 실습
   - Docker Compose로 전체 플로우 검증
   - Python/Go Auth Server 구현

6. 실제 배포
   - Terraform 인프라 코드
   - EKS 배포 매니페스트
   - 운영 체크리스트
```

이제 여러분은 Amazon MQ for RabbitMQ 환경에서
vhost/queue 단위 동적 권한 제어 시스템을 설계하고 구현할 수 있습니다.
