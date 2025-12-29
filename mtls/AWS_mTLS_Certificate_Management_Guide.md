# AWS mTLS 证书申请和管理完整指南

**作者**: RJ.Wang  
**邮箱**: wangrenjun@gmail.com  
**创建时间**: 2025-12-26  
**更新时间**: 2025-12-26

---

## 🔐 概述

本文档详细介绍在 AWS 中申请、管理和维护 mTLS 证书的完整流程，包括最佳实践、生命周期管理和官方 SOP。

## 🏗️ AWS 证书服务架构

```mermaid
graph TB
    subgraph Public["🌐 公有证书服务"]
        ACM[📜 AWS Certificate Manager<br/>公有 SSL/TLS 证书]
        LetsEncrypt[🔒 Let's Encrypt 集成<br/>免费 DV 证书]
    end
    
    subgraph Private["🏢 私有证书服务"]
        PrivateCA[🏛️ AWS Private CA<br/>私有证书颁发机构]
        IoTCerts[📱 AWS IoT Core<br/>设备证书管理]
    end
    
    subgraph Services["⚙️ 集成服务"]
        ALB[🔄 Application Load Balancer]
        CloudFront[☁️ CloudFront]
        APIGateway[🚪 API Gateway]
        EKS[🚢 Amazon EKS]
    end
    
    ACM --> ALB
    ACM --> CloudFront
    ACM --> APIGateway
    PrivateCA --> EKS
    PrivateCA --> IoTCerts
    IoTCerts --> Device[📱 IoT 设备]
    
    classDef public fill:#e3f2fd,stroke:#1976d2
    classDef private fill:#fff3e0,stroke:#f57c00
    classDef service fill:#e8f5e8,stroke:#388e3c
    classDef device fill:#f3e5f5,stroke:#9c27b0
    
    class ACM,LetsEncrypt public
    class PrivateCA,IoTCerts private
    class ALB,CloudFront,APIGateway,EKS service
    class Device device
```

## 📋 证书类型和使用场景

### 证书服务对比

| 服务 | 用途 | 证书类型 | 适用场景 | 费用 |
|------|------|----------|----------|------|
| **ACM 公有证书** | 公网服务 | DV/OV 证书 | Web 应用、API | 免费 |
| **ACM 私有证书** | 内部服务 | 企业内部证书 | 微服务、内网 | 按证书收费 |
| **AWS Private CA** | 证书颁发 | 根/中间 CA | 企业 PKI | 按 CA 收费 |
| **IoT Core 证书** | 设备认证 | 设备证书 | IoT 设备 | 免费 |

### mTLS 使用场景

```mermaid
flowchart TD
    Start([🚀 需要 mTLS]) --> Type{🤔 应用类型}
    
    Type -->|Web 应用| Web[🌐 Web 服务 mTLS]
    Type -->|IoT 设备| IoT[📱 IoT 设备 mTLS]
    Type -->|微服务| Micro[🔧 微服务 mTLS]
    Type -->|API 网关| API[🚪 API Gateway mTLS]
    
    Web --> ALBmTLS[🔄 ALB + ACM 证书]
    IoT --> IoTCore[☁️ IoT Core + 设备证书]
    Micro --> ServiceMesh[🕸️ Service Mesh + Private CA]
    API --> APIGWmTLS[🚪 API Gateway + Trust Store]
    
    classDef start fill:#e8f5e8,stroke:#388e3c
    classDef decision fill:#fff3e0,stroke:#f57c00
    classDef solution fill:#e3f2fd,stroke:#1976d2
    
    class Start start
    class Type decision
    class Web,IoT,Micro,API,ALBmTLS,IoTCore,ServiceMesh,APIGWmTLS solution
```

## 🔑 证书申请流程

### 1. ACM 公有证书申请

#### 控制台方式
```mermaid
flowchart TD
    Start([🚀 开始申请]) --> Console[🖥️ 打开 ACM 控制台]
    Console --> Request[📝 请求证书]
    Request --> Domain[🌐 输入域名<br/>支持通配符]
    Domain --> Validation[✅ 选择验证方式]
    Validation --> DNS[📋 DNS 验证<br/>推荐自动续期]
    Validation --> Email[📧 邮件验证<br/>手动验证]
    DNS --> CNAME[📝 添加 CNAME 记录]
    Email --> ClickLink[🔗 点击邮件链接]
    CNAME --> Issued[🎉 证书颁发]
    ClickLink --> Issued
    
    classDef start fill:#e8f5e8,stroke:#388e3c
    classDef process fill:#e3f2fd,stroke:#1976d2
    classDef validation fill:#fff3e0,stroke:#f57c00
    classDef success fill:#e8f5e8,stroke:#388e3c
    
    class Start,Issued start
    class Console,Request,Domain,CNAME,ClickLink process
    class Validation,DNS,Email validation
```

#### CLI 方式
```bash
# 请求公有证书（DNS 验证）
aws acm request-certificate \
    --domain-name example.com \
    --subject-alternative-names "*.example.com" \
    --validation-method DNS \
    --region us-east-1

# 获取验证记录
aws acm describe-certificate \
    --certificate-arn arn:aws:acm:us-east-1:123456789012:certificate/12345678-1234-1234-1234-123456789012 \
    --query 'Certificate.DomainValidationOptions'

# 等待证书颁发
aws acm wait certificate-validated \
    --certificate-arn arn:aws:acm:us-east-1:123456789012:certificate/12345678-1234-1234-1234-123456789012
```

### 2. AWS Private CA 证书申请

#### 创建私有 CA
```bash
# 创建根 CA
aws acm-pca create-certificate-authority \
    --certificate-authority-configuration file://ca-config.json \
    --certificate-authority-type ROOT \
    --revocation-configuration file://revocation-config.json \
    --region us-east-1

# CA 配置文件示例 (ca-config.json)
cat > ca-config.json << 'EOF'
{
    "KeyAlgorithm": "RSA_2048",
    "SigningAlgorithm": "SHA256WITHRSA",
    "Subject": {
        "Country": "CN",
        "Organization": "MyCompany",
        "OrganizationalUnit": "IT Department",
        "CommonName": "MyCompany Root CA"
    }
}
EOF

# 撤销配置文件 (revocation-config.json)
cat > revocation-config.json << 'EOF'
{
    "CrlConfiguration": {
        "Enabled": true,
        "ExpirationInDays": 7,
        "S3BucketName": "my-ca-crl-bucket"
    },
    "OcspConfiguration": {
        "Enabled": true
    }
}
EOF
```

#### 激活 CA 并颁发证书
```bash
# 获取 CA CSR
aws acm-pca get-certificate-authority-csr \
    --certificate-authority-arn arn:aws:acm-pca:us-east-1:123456789012:certificate-authority/12345678-1234-1234-1234-123456789012 \
    --output text > ca.csr

# 自签名根证书
aws acm-pca issue-certificate \
    --certificate-authority-arn arn:aws:acm-pca:us-east-1:123456789012:certificate-authority/12345678-1234-1234-1234-123456789012 \
    --csr fileb://ca.csr \
    --signing-algorithm SHA256WITHRSA \
    --template-arn arn:aws:acm-pca:::template/RootCACertificate/V1 \
    --validity Value=10,Type=YEARS

# 导入 CA 证书
aws acm-pca import-certificate-authority-certificate \
    --certificate-authority-arn arn:aws:acm-pca:us-east-1:123456789012:certificate-authority/12345678-1234-1234-1234-123456789012 \
    --certificate fileb://ca-cert.pem
```

### 3. IoT Core 设备证书申请

#### 使用 AWS IoT 生成
```bash
# 创建设备证书
aws iot create-keys-and-certificate \
    --set-as-active \
    --certificate-pem-outfile device-cert.pem \
    --public-key-outfile device-public.key \
    --private-key-outfile device-private.key \
    --region us-east-1

# 创建 IoT 策略
aws iot create-policy \
    --policy-name MyDevicePolicy \
    --policy-document file://device-policy.json

# 附加策略到证书
aws iot attach-policy \
    --policy-name MyDevicePolicy \
    --target arn:aws:iot:us-east-1:123456789012:cert/certificateId
```

#### 使用自有 CA 签发
```bash
# 注册 CA 证书
aws iot register-ca-certificate \
    --ca-certificate file://ca-cert.pem \
    --verification-cert file://verification-cert.pem \
    --set-as-active \
    --allow-auto-registration

# 使用 CA 签发设备证书
openssl genrsa -out device-private.key 2048
openssl req -new -key device-private.key -out device.csr
openssl x509 -req -in device.csr -CA ca-cert.pem -CAkey ca-private.key -CAcreateserial -out device-cert.pem -days 365

# 注册设备证书
aws iot register-certificate \
    --certificate-pem file://device-cert.pem \
    --ca-certificate-pem file://ca-cert.pem \
    --set-as-active
```

## 🔄 证书生命周期管理

### 证书状态管理

```mermaid
stateDiagram-v2
    [*] --> PENDING_VALIDATION: 申请证书
    PENDING_VALIDATION --> ISSUED: 验证通过
    PENDING_VALIDATION --> FAILED: 验证失败
    ISSUED --> EXPIRED: 到期
    ISSUED --> REVOKED: 主动撤销
    EXPIRED --> [*]: 删除
    REVOKED --> [*]: 删除
    FAILED --> [*]: 删除
    
    note right of ISSUED
        正常使用状态
        可以部署到服务
    end note
    
    note right of EXPIRED
        需要续期或替换
        服务可能中断
    end note
```

### 自动化续期策略

#### ACM 自动续期
```python
#!/usr/bin/env python3
"""
ACM 证书自动续期监控脚本
作者: RJ.Wang
"""

import boto3
import datetime
from botocore.exceptions import ClientError

class ACMCertificateManager:
    def __init__(self, region='us-east-1'):
        self.acm_client = boto3.client('acm', region_name=region)
        self.cloudwatch = boto3.client('cloudwatch', region_name=region)
    
    def list_certificates(self):
        """列出所有证书"""
        try:
            response = self.acm_client.list_certificates(
                CertificateStatuses=['ISSUED']
            )
            return response['CertificateSummaryList']
        except ClientError as e:
            print(f"❌ 获取证书列表失败: {e}")
            return []
    
    def check_certificate_expiry(self, cert_arn, days_threshold=30):
        """检查证书过期时间"""
        try:
            response = self.acm_client.describe_certificate(
                CertificateArn=cert_arn
            )
            
            cert = response['Certificate']
            expiry_date = cert['NotAfter']
            days_left = (expiry_date.date() - datetime.date.today()).days
            
            return {
                'domain_name': cert['DomainName'],
                'days_left': days_left,
                'expiry_date': expiry_date,
                'needs_attention': days_left < days_threshold,
                'renewal_eligibility': cert.get('RenewalEligibility', 'INELIGIBLE')
            }
            
        except ClientError as e:
            print(f"❌ 检查证书失败: {e}")
            return None
    
    def send_cloudwatch_metric(self, cert_arn, days_left):
        """发送 CloudWatch 指标"""
        try:
            self.cloudwatch.put_metric_data(
                Namespace='ACM/Certificates',
                MetricData=[
                    {
                        'MetricName': 'DaysToExpiry',
                        'Dimensions': [
                            {
                                'Name': 'CertificateArn',
                                'Value': cert_arn
                            }
                        ],
                        'Value': days_left,
                        'Unit': 'Count'
                    }
                ]
            )
        except ClientError as e:
            print(f"❌ 发送指标失败: {e}")
    
    def monitor_certificates(self):
        """监控所有证书"""
        certificates = self.list_certificates()
        
        for cert in certificates:
            cert_info = self.check_certificate_expiry(cert['CertificateArn'])
            
            if cert_info:
                print(f"📜 证书: {cert_info['domain_name']}")
                print(f"⏰ 剩余天数: {cert_info['days_left']}")
                print(f"🔄 续期资格: {cert_info['renewal_eligibility']}")
                
                # 发送监控指标
                self.send_cloudwatch_metric(
                    cert['CertificateArn'], 
                    cert_info['days_left']
                )
                
                # 检查是否需要关注
                if cert_info['needs_attention']:
                    if cert_info['renewal_eligibility'] == 'ELIGIBLE':
                        print(f"✅ 证书将自动续期")
                    else:
                        print(f"⚠️ 证书需要手动处理")
                        self.send_alert(cert_info)
                
                print("-" * 50)
    
    def send_alert(self, cert_info):
        """发送告警（可集成 SNS）"""
        print(f"🚨 告警: 证书 {cert_info['domain_name']} 将在 {cert_info['days_left']} 天后过期")
        # 这里可以集成 SNS 发送邮件或短信告警

# 使用示例
if __name__ == "__main__":
    manager = ACMCertificateManager()
    manager.monitor_certificates()
```

#### IoT 证书轮换
```python
#!/usr/bin/env python3
"""
IoT 设备证书轮换脚本
作者: RJ.Wang
"""

import boto3
import json
from datetime import datetime, timedelta

class IoTCertificateRotator:
    def __init__(self, region='us-east-1'):
        self.iot_client = boto3.client('iot', region_name=region)
    
    def create_rotation_policy(self, policy_name, thing_name):
        """创建证书轮换策略"""
        policy_document = {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Action": [
                        "iot:Connect"
                    ],
                    "Resource": f"arn:aws:iot:{self.iot_client.meta.region_name}:*:client/{thing_name}"
                },
                {
                    "Effect": "Allow",
                    "Action": [
                        "iot:Publish",
                        "iot:Subscribe",
                        "iot:Receive"
                    ],
                    "Resource": [
                        f"arn:aws:iot:{self.iot_client.meta.region_name}:*:topic/device/{thing_name}/*",
                        f"arn:aws:iot:{self.iot_client.meta.region_name}:*:topicfilter/device/{thing_name}/*"
                    ]
                }
            ]
        }
        
        try:
            self.iot_client.create_policy(
                policyName=policy_name,
                policyDocument=json.dumps(policy_document)
            )
            print(f"✅ 创建策略成功: {policy_name}")
        except Exception as e:
            print(f"❌ 创建策略失败: {e}")
    
    def rotate_device_certificate(self, old_cert_id, thing_name):
        """轮换设备证书"""
        try:
            # 1. 创建新证书
            response = self.iot_client.create_keys_and_certificate(
                setAsActive=False
            )
            
            new_cert_id = response['certificateId']
            new_cert_arn = response['certificateArn']
            
            print(f"🆕 创建新证书: {new_cert_id}")
            
            # 2. 获取旧证书的策略
            old_policies = self.iot_client.list_attached_policies(
                target=f"arn:aws:iot:{self.iot_client.meta.region_name}:*:cert/{old_cert_id}"
            )
            
            # 3. 将策略附加到新证书
            for policy in old_policies['policies']:
                self.iot_client.attach_policy(
                    policyName=policy['policyName'],
                    target=new_cert_arn
                )
                print(f"📋 附加策略: {policy['policyName']}")
            
            # 4. 将新证书附加到 Thing
            if thing_name:
                self.iot_client.attach_thing_principal(
                    thingName=thing_name,
                    principal=new_cert_arn
                )
                print(f"🔗 附加到 Thing: {thing_name}")
            
            # 5. 激活新证书
            self.iot_client.update_certificate(
                certificateId=new_cert_id,
                newStatus='ACTIVE'
            )
            print(f"✅ 激活新证书")
            
            # 6. 停用旧证书（给设备时间更新）
            # 建议在设备确认使用新证书后再执行
            print(f"⚠️ 请在设备更新证书后手动停用旧证书: {old_cert_id}")
            
            return {
                'new_certificate_id': new_cert_id,
                'new_certificate_arn': new_cert_arn,
                'certificate_pem': response['certificatePem'],
                'key_pair': response['keyPair']
            }
            
        except Exception as e:
            print(f"❌ 证书轮换失败: {e}")
            return None
    
    def schedule_certificate_rotation(self, cert_id, days_before_expiry=30):
        """计划证书轮换"""
        try:
            # 获取证书信息
            response = self.iot_client.describe_certificate(
                certificateId=cert_id
            )
            
            cert = response['certificateDescription']
            expiry_date = cert['validity']['notAfter']
            rotation_date = expiry_date - timedelta(days=days_before_expiry)
            
            print(f"📅 证书过期时间: {expiry_date}")
            print(f"🔄 计划轮换时间: {rotation_date}")
            
            # 这里可以集成 EventBridge 创建定时任务
            return rotation_date
            
        except Exception as e:
            print(f"❌ 计划轮换失败: {e}")
            return None

# 使用示例
if __name__ == "__main__":
    rotator = IoTCertificateRotator()
    
    # 轮换证书
    result = rotator.rotate_device_certificate(
        old_cert_id="old-certificate-id",
        thing_name="my-device-001"
    )
    
    if result:
        print(f"🎉 证书轮换成功")
        print(f"新证书 ID: {result['new_certificate_id']}")
```

## 📊 监控和告警

### CloudWatch 监控配置

```mermaid
graph TB
    subgraph Metrics["📊 监控指标"]
        CertExpiry[⏰ 证书过期时间<br/>DaysToExpiry]
        CertStatus[📋 证书状态<br/>CertificateStatus]
        RenewalStatus[🔄 续期状态<br/>RenewalStatus]
    end
    
    subgraph Alarms["🚨 告警规则"]
        ExpiryAlarm[⚠️ 30天内过期告警]
        FailureAlarm[❌ 续期失败告警]
        StatusAlarm[🔍 状态异常告警]
    end
    
    subgraph Actions["🔧 响应动作"]
        SNS[📧 SNS 通知]
        Lambda[⚡ Lambda 自动处理]
        Ticket[🎫 创建工单]
    end
    
    Metrics --> Alarms
    Alarms --> Actions
    
    classDef metrics fill:#e3f2fd,stroke:#1976d2
    classDef alarms fill:#fff3e0,stroke:#f57c00
    classDef actions fill:#e8f5e8,stroke:#388e3c
    
    class CertExpiry,CertStatus,RenewalStatus metrics
    class ExpiryAlarm,FailureAlarm,StatusAlarm alarms
    class SNS,Lambda,Ticket actions
```

### CloudWatch 告警配置
```bash
# 创建证书过期告警
aws cloudwatch put-metric-alarm \
    --alarm-name "ACM-Certificate-Expiry-Warning" \
    --alarm-description "Certificate expiring within 30 days" \
    --metric-name DaysToExpiry \
    --namespace ACM/Certificates \
    --statistic Minimum \
    --period 86400 \
    --threshold 30 \
    --comparison-operator LessThanThreshold \
    --evaluation-periods 1 \
    --alarm-actions arn:aws:sns:us-east-1:123456789012:certificate-alerts

# 创建 SNS 主题
aws sns create-topic --name certificate-alerts

# 订阅邮件通知
aws sns subscribe \
    --topic-arn arn:aws:sns:us-east-1:123456789012:certificate-alerts \
    --protocol email \
    --notification-endpoint admin@example.com
```

## 🔒 安全最佳实践

### 1. 账户隔离策略

```mermaid
graph TB
    subgraph Production["🏭 生产环境账户"]
        ProdCA[🏛️ 生产 Root CA]
        ProdCerts[📜 生产证书]
    end
    
    subgraph Staging["🧪 测试环境账户"]
        TestCA[🏛️ 测试 Root CA]
        TestCerts[📜 测试证书]
    end
    
    subgraph Development["💻 开发环境账户"]
        DevCA[🏛️ 开发 Root CA]
        DevCerts[📜 开发证书]
    end
    
    subgraph Security["🔐 安全控制"]
        MFA[🔑 多因素认证]
        IAM[👤 IAM 角色分离]
        CloudTrail[📝 CloudTrail 审计]
    end
    
    Security --> Production
    Security --> Staging
    Security --> Development
    
    classDef prod fill:#ffebee,stroke:#d32f2f
    classDef test fill:#fff3e0,stroke:#f57c00
    classDef dev fill:#e8f5e8,stroke:#388e3c
    classDef security fill:#e3f2fd,stroke:#1976d2
    
    class ProdCA,ProdCerts prod
    class TestCA,TestCerts test
    class DevCA,DevCerts dev
    class MFA,IAM,CloudTrail security
```

### 2. IAM 权限策略

#### 证书管理员策略
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ACMFullAccess",
            "Effect": "Allow",
            "Action": [
                "acm:*"
            ],
            "Resource": "*"
        },
        {
            "Sid": "PrivateCAFullAccess",
            "Effect": "Allow",
            "Action": [
                "acm-pca:*"
            ],
            "Resource": "*"
        },
        {
            "Sid": "IoTCertificateManagement",
            "Effect": "Allow",
            "Action": [
                "iot:CreateKeysAndCertificate",
                "iot:DescribeCertificate",
                "iot:UpdateCertificate",
                "iot:DeleteCertificate",
                "iot:AttachPolicy",
                "iot:DetachPolicy"
            ],
            "Resource": "*"
        },
        {
            "Sid": "RequireMFA",
            "Effect": "Deny",
            "Action": [
                "acm:DeleteCertificate",
                "acm-pca:DeleteCertificateAuthority",
                "iot:DeleteCertificate"
            ],
            "Resource": "*",
            "Condition": {
                "BoolIfExists": {
                    "aws:MultiFactorAuthPresent": "false"
                }
            }
        }
    ]
}
```

#### 证书使用者策略
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CertificateReadOnly",
            "Effect": "Allow",
            "Action": [
                "acm:DescribeCertificate",
                "acm:ListCertificates",
                "acm:GetCertificate"
            ],
            "Resource": "*"
        },
        {
            "Sid": "IoTCertificateIssue",
            "Effect": "Allow",
            "Action": [
                "iot:CreateKeysAndCertificate",
                "iot:AttachPolicy"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iot:PolicyName": "DevicePolicy-${aws:username}"
                }
            }
        }
    ]
}
```

### 3. 证书固定 (Certificate Pinning)

```python
#!/usr/bin/env python3
"""
证书固定验证示例
作者: RJ.Wang
"""

import ssl
import hashlib
import requests
from urllib3.util import connection

class CertificatePinner:
    def __init__(self, pinned_certs):
        """
        初始化证书固定器
        pinned_certs: 固定的证书指纹列表
        """
        self.pinned_certs = pinned_certs
    
    def get_cert_fingerprint(self, cert_der):
        """获取证书指纹"""
        return hashlib.sha256(cert_der).hexdigest()
    
    def verify_certificate_chain(self, hostname, port=443):
        """验证证书链"""
        try:
            # 获取证书链
            context = ssl.create_default_context()
            with ssl.create_connection((hostname, port)) as sock:
                with context.wrap_socket(sock, server_hostname=hostname) as ssock:
                    cert_chain = ssock.getpeercert_chain()
            
            # 验证证书固定
            for cert in cert_chain:
                cert_der = cert.public_bytes(encoding=ssl.Encoding.DER)
                fingerprint = self.get_cert_fingerprint(cert_der)
                
                if fingerprint in self.pinned_certs:
                    print(f"✅ 证书验证通过: {fingerprint[:16]}...")
                    return True
            
            print(f"❌ 证书固定验证失败")
            return False
            
        except Exception as e:
            print(f"❌ 证书验证异常: {e}")
            return False

# 使用示例
pinned_certificates = [
    "a1b2c3d4e5f6...",  # 预期的证书指纹
    "f6e5d4c3b2a1..."   # 备用证书指纹
]

pinner = CertificatePinner(pinned_certificates)
is_valid = pinner.verify_certificate_chain("api.example.com")
```

## 📚 官方文档和最佳实践链接

### 🔗 核心文档

#### AWS Certificate Manager (ACM)
- **[ACM 最佳实践](https://docs.aws.amazon.com/acm/latest/userguide/acm-bestpractices.html)** ⭐
  - 账户级别隔离
  - CloudFormation 集成
  - 证书固定策略
  - 域名验证最佳实践

- **[ACM 用户指南](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)**
  - 证书申请和管理
  - 自动续期配置
  - 服务集成指南

- **[ACM 证书管理](https://docs.aws.amazon.com/acm/latest/userguide/cetificate-management.html)**
  - 证书生命周期管理
  - 证书导入和导出
  - 证书删除策略

#### AWS Private Certificate Authority
- **[Private CA 最佳实践](https://docs.aws.amazon.com/privateca/latest/userguide/ca-best-practices.html)** ⭐
  - CA 结构设计
  - 根 CA 保护策略
  - 角色分离原则
  - 撤销管理

- **[Private CA 用户指南](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html)**
  - 私有 CA 创建
  - 证书模板配置
  - OCSP 和 CRL 配置

#### AWS IoT Core 证书管理
- **[IoT 安全最佳实践](https://docs.aws.amazon.com/iot/latest/developerguide/security-best-practices.html)** ⭐
  - 设备证书管理
  - 客户端 ID 限制
  - 最小权限原则

- **[IoT 设备预配置](https://docs.aws.amazon.com/iot/latest/developerguide/iot-provision.html)**
  - 设备预配置选项
  - 即时预配置 (JITP)
  - 批量预配置策略

- **[IoT 证书生命周期](https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html)**
  - X.509 证书管理
  - 证书注册和激活
  - 多账户证书使用

### 📖 白皮书和指南

#### 官方白皮书
- **[设备制造和预配置白皮书](https://docs.aws.amazon.com/whitepapers/latest/device-manufacturing-provisioning/device-manufacturing-provisioning.html)** ⭐
  - 设备证书制造流程
  - 预配置策略选择
  - 安全考虑因素

#### 博客文章
- **[工业 IoT 十大安全黄金法则](https://aws.amazon.com/blogs/iot/ten-security-golden-rules-for-industrial-iot-solutions/)**
  - 工业 IoT 安全实践
  - 证书管理策略
  - 网络安全配置

### 🛠️ 工具和 SDK

#### AWS CLI 参考
- **[ACM CLI 命令](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/acm/index.html)**
- **[Private CA CLI 命令](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/acm-pca/index.html)**
- **[IoT CLI 命令](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/iot/index.html)**

#### SDK 文档
- **[AWS SDK for Python (Boto3)](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/acm.html)**
- **[AWS IoT Device SDKs](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sdks.html)**

## 🚀 快速开始检查清单

### 📋 证书申请前检查
- [ ] 确定证书类型（公有/私有/IoT）
- [ ] 选择合适的验证方式（DNS/邮件）
- [ ] 准备域名控制权证明
- [ ] 配置 IAM 权限
- [ ] 启用 CloudTrail 审计

### 🔧 部署前检查
- [ ] 验证证书状态为 ISSUED
- [ ] 确认证书包含所需域名
- [ ] 测试证书链完整性
- [ ] 配置监控和告警
- [ ] 准备回滚计划

### 📊 运维检查
- [ ] 设置证书过期监控
- [ ] 配置自动续期（如适用）
- [ ] 定期审查证书使用情况
- [ ] 维护证书清单
- [ ] 制定应急响应计划

---

**最后更新**: 2025-12-26

## 📞 支持和联系

如有问题或需要支持，请参考：
- AWS 技术支持中心
- AWS 论坛和社区
- AWS 文档反馈