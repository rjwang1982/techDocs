# AWS IoT Core MQTT 通信 mTLS 配置指南

**作者**: RJ.Wang  
**邮箱**: wangrenjun@gmail.com  
**创建时间**: 2025-12-26  
**更新时间**: 2025-12-26

---

## 🔐 概述

AWS IoT Core 支持使用 X.509 客户端证书进行双向 TLS (mTLS) 认证，确保 MQTT 通信的安全性。本文档详细介绍如何配置和使用 mTLS 进行 IoT 设备认证。

## 🏗️ 架构图

```mermaid
graph TB
    Device[📱 IoT 设备<br/>客户端证书] --> TLS[🔒 TLS 1.2/1.3<br/>双向认证]
    TLS --> IoTCore[☁️ AWS IoT Core<br/>消息代理]
    IoTCore --> Rules[⚙️ IoT Rules Engine]
    IoTCore --> Shadow[👤 Device Shadow]
    
    subgraph Certificates["🔐 证书管理"]
        ClientCert[📜 客户端证书<br/>设备唯一标识]
        RootCA[🏛️ Amazon Root CA<br/>服务器验证]
        Policy[📋 IoT Policy<br/>权限控制]
    end
    
    Device -.-> ClientCert
    Device -.-> RootCA
    ClientCert -.-> Policy
    
    classDef device fill:#e3f2fd,stroke:#1976d2
    classDef security fill:#fff3e0,stroke:#f57c00
    classDef service fill:#e8f5e8,stroke:#388e3c
    classDef cert fill:#f3e5f5,stroke:#9c27b0
    
    class Device device
    class TLS security
    class IoTCore,Rules,Shadow service
    class ClientCert,RootCA,Policy cert
```

## 📋 协议和端口配置

### MQTT 连接选项

| 协议 | 端口 | 认证方式 | ALPN | 用途 |
|------|------|----------|------|------|
| **MQTT** | 8883 | X.509 客户端证书 | N/A | 标准 MQTT 连接 |
| **MQTT** | 443 | X.509 客户端证书 | `x-amzn-mqtt-ca` | 防火墙友好 |
| **MQTT over WSS** | 443 | SigV4 签名 | N/A | Web 应用 |
| **HTTPS** | 8443 | X.509 客户端证书 | N/A | 仅发布消息 |

### 推荐配置
- **生产环境**: 使用端口 8883，标准 MQTT over TLS
- **受限网络**: 使用端口 443 + ALPN `x-amzn-mqtt-ca`
- **Web 应用**: 使用 MQTT over WebSocket (WSS)

## 🔑 证书创建和管理

### 1. 使用 AWS IoT 生成证书

#### 控制台方式
```mermaid
flowchart TD
    Start([🚀 开始]) --> Console[🖥️ 打开 IoT 控制台]
    Console --> Security[🔒 Security > Certificates]
    Security --> Create[➕ Create Certificate]
    Create --> OneClick[⚡ One-click creation]
    OneClick --> Download[📥 下载证书文件]
    Download --> Activate[✅ 激活证书]
    Activate --> Policy[📋 附加策略]
    Policy --> Install[📲 安装到设备]
    
    classDef start fill:#e8f5e8,stroke:#388e3c
    classDef process fill:#e3f2fd,stroke:#1976d2
    classDef action fill:#fff3e0,stroke:#f57c00
    
    class Start start
    class Console,Security,Download,Install process
    class Create,OneClick,Activate,Policy action
```

#### CLI 方式
```bash
# 创建并激活证书
aws iot create-keys-and-certificate \
    --set-as-active \
    --certificate-pem-outfile device-cert.pem \
    --public-key-outfile device-public.key \
    --private-key-outfile device-private.key \
    --region us-east-1

# 下载 Amazon Root CA 证书
curl -o AmazonRootCA1.pem https://www.amazontrust.com/repository/AmazonRootCA1.pem
```

### 2. 证书文件说明

| 文件 | 用途 | 存储位置 |
|------|------|----------|
| `device-cert.pem` | 客户端证书 | 设备安全存储 |
| `device-private.key` | 私钥 | 设备安全存储（不可泄露） |
| `device-public.key` | 公钥 | 可选，用于验证 |
| `AmazonRootCA1.pem` | 根 CA 证书 | 验证服务器身份 |

### 3. IoT 策略配置

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iot:Connect"
      ],
      "Resource": "arn:aws:iot:us-east-1:123456789012:client/${iot:Certificate.Subject.CommonName}"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Publish"
      ],
      "Resource": "arn:aws:iot:us-east-1:123456789012:topic/device/${iot:Certificate.Subject.CommonName}/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Subscribe",
        "iot:Receive"
      ],
      "Resource": [
        "arn:aws:iot:us-east-1:123456789012:topicfilter/device/${iot:Certificate.Subject.CommonName}/*",
        "arn:aws:iot:us-east-1:123456789012:topic/device/${iot:Certificate.Subject.CommonName}/*"
      ]
    }
  ]
}
```

## 💻 客户端连接示例

### Python 示例 (paho-mqtt)

```python
#!/usr/bin/env python3
"""
AWS IoT Core MQTT mTLS 连接示例
作者: RJ.Wang
"""

import ssl
import json
import time
import paho.mqtt.client as mqtt

# 配置参数
IOT_ENDPOINT = "your-endpoint.iot.us-east-1.amazonaws.com"
CLIENT_ID = "my-device-001"
TOPIC_PUB = f"device/{CLIENT_ID}/telemetry"
TOPIC_SUB = f"device/{CLIENT_ID}/commands"

# 证书文件路径
CERT_FILE = "device-cert.pem"
KEY_FILE = "device-private.key"
CA_FILE = "AmazonRootCA1.pem"

class IoTMQTTClient:
    def __init__(self):
        self.client = mqtt.Client(client_id=CLIENT_ID)
        self.setup_tls()
        self.setup_callbacks()
    
    def setup_tls(self):
        """配置 TLS 证书"""
        context = ssl.create_default_context(ssl.Purpose.SERVER_AUTH)
        context.check_hostname = False
        context.load_verify_locations(CA_FILE)
        context.load_cert_chain(CERT_FILE, KEY_FILE)
        
        self.client.tls_set_context(context)
        # 或者使用简化方式
        # self.client.tls_set(ca_certs=CA_FILE, 
        #                    certfile=CERT_FILE, 
        #                    keyfile=KEY_FILE, 
        #                    cert_reqs=ssl.CERT_REQUIRED, 
        #                    tls_version=ssl.PROTOCOL_TLSv1_2)
    
    def setup_callbacks(self):
        """设置回调函数"""
        self.client.on_connect = self.on_connect
        self.client.on_message = self.on_message
        self.client.on_disconnect = self.on_disconnect
        self.client.on_log = self.on_log
    
    def on_connect(self, client, userdata, flags, rc):
        """连接回调"""
        if rc == 0:
            print(f"✅ 成功连接到 AWS IoT Core")
            # 订阅命令主题
            client.subscribe(TOPIC_SUB, qos=1)
            print(f"📡 订阅主题: {TOPIC_SUB}")
        else:
            print(f"❌ 连接失败，错误代码: {rc}")
    
    def on_message(self, client, userdata, msg):
        """消息接收回调"""
        try:
            payload = json.loads(msg.payload.decode())
            print(f"📨 收到消息: {msg.topic}")
            print(f"📄 内容: {payload}")
        except Exception as e:
            print(f"❌ 消息解析错误: {e}")
    
    def on_disconnect(self, client, userdata, rc):
        """断开连接回调"""
        print(f"🔌 连接断开，代码: {rc}")
    
    def on_log(self, client, userdata, level, buf):
        """日志回调"""
        print(f"🔍 日志: {buf}")
    
    def connect(self):
        """连接到 AWS IoT Core"""
        try:
            print(f"🔗 连接到: {IOT_ENDPOINT}:8883")
            self.client.connect(IOT_ENDPOINT, 8883, 60)
            return True
        except Exception as e:
            print(f"❌ 连接异常: {e}")
            return False
    
    def publish_telemetry(self, data):
        """发布遥测数据"""
        try:
            payload = json.dumps(data)
            result = self.client.publish(TOPIC_PUB, payload, qos=1)
            if result.rc == mqtt.MQTT_ERR_SUCCESS:
                print(f"📤 发送成功: {TOPIC_PUB}")
            else:
                print(f"❌ 发送失败: {result.rc}")
        except Exception as e:
            print(f"❌ 发送异常: {e}")
    
    def start_loop(self):
        """启动消息循环"""
        self.client.loop_start()
    
    def stop(self):
        """停止客户端"""
        self.client.loop_stop()
        self.client.disconnect()

def main():
    """主函数"""
    client = IoTMQTTClient()
    
    if not client.connect():
        return
    
    client.start_loop()
    
    try:
        # 模拟发送遥测数据
        counter = 0
        while True:
            telemetry = {
                "timestamp": int(time.time()),
                "device_id": CLIENT_ID,
                "temperature": 25.5 + (counter % 10),
                "humidity": 60.0 + (counter % 20),
                "counter": counter
            }
            
            client.publish_telemetry(telemetry)
            counter += 1
            time.sleep(30)  # 每30秒发送一次
            
    except KeyboardInterrupt:
        print("\n🛑 用户中断")
    finally:
        client.stop()
        print("👋 客户端已停止")

if __name__ == "__main__":
    main()
```

### Node.js 示例 (AWS IoT Device SDK)

```javascript
/**
 * AWS IoT Core MQTT mTLS 连接示例 (Node.js)
 * 作者: RJ.Wang
 */

const awsIot = require('aws-iot-device-sdk');
const fs = require('fs');

// 配置参数
const config = {
    keyPath: 'device-private.key',
    certPath: 'device-cert.pem',
    caPath: 'AmazonRootCA1.pem',
    clientId: 'my-device-node-001',
    host: 'your-endpoint.iot.us-east-1.amazonaws.com',
    port: 8883,
    debug: true
};

// 主题配置
const topics = {
    telemetry: `device/${config.clientId}/telemetry`,
    commands: `device/${config.clientId}/commands`
};

class IoTDevice {
    constructor() {
        this.device = awsIot.device(config);
        this.setupEventHandlers();
        this.counter = 0;
    }

    setupEventHandlers() {
        this.device.on('connect', () => {
            console.log('✅ 成功连接到 AWS IoT Core');
            
            // 订阅命令主题
            this.device.subscribe(topics.commands);
            console.log(`📡 订阅主题: ${topics.commands}`);
            
            // 开始发送遥测数据
            this.startTelemetry();
        });

        this.device.on('message', (topic, payload) => {
            try {
                const message = JSON.parse(payload.toString());
                console.log(`📨 收到消息: ${topic}`);
                console.log(`📄 内容:`, message);
                
                // 处理命令
                this.handleCommand(message);
            } catch (error) {
                console.error('❌ 消息解析错误:', error);
            }
        });

        this.device.on('close', () => {
            console.log('🔌 连接已关闭');
        });

        this.device.on('reconnect', () => {
            console.log('🔄 正在重连...');
        });

        this.device.on('offline', () => {
            console.log('📴 设备离线');
        });

        this.device.on('error', (error) => {
            console.error('❌ 连接错误:', error);
        });
    }

    handleCommand(command) {
        switch (command.action) {
            case 'reboot':
                console.log('🔄 收到重启命令');
                // 执行重启逻辑
                break;
            case 'update_config':
                console.log('⚙️ 收到配置更新命令');
                // 执行配置更新逻辑
                break;
            default:
                console.log(`❓ 未知命令: ${command.action}`);
        }
    }

    startTelemetry() {
        setInterval(() => {
            const telemetry = {
                timestamp: Date.now(),
                device_id: config.clientId,
                temperature: 25.5 + (this.counter % 10),
                humidity: 60.0 + (this.counter % 20),
                battery: 100 - (this.counter % 50),
                counter: this.counter
            };

            this.device.publish(topics.telemetry, JSON.stringify(telemetry));
            console.log(`📤 发送遥测数据: ${this.counter}`);
            
            this.counter++;
        }, 30000); // 每30秒发送一次
    }

    sendCommand(deviceId, command) {
        const commandTopic = `device/${deviceId}/commands`;
        this.device.publish(commandTopic, JSON.stringify(command));
        console.log(`📤 发送命令到 ${deviceId}:`, command);
    }
}

// 启动设备
const device = new IoTDevice();

// 优雅关闭
process.on('SIGINT', () => {
    console.log('\n🛑 正在关闭设备...');
    device.device.end();
    process.exit(0);
});
```

## 🔧 高级配置

### 1. 自定义认证

```mermaid
graph TB
    Device[📱 设备] --> CustomAuth[🔐 自定义认证器]
    CustomAuth --> Lambda[⚡ Lambda 函数<br/>验证逻辑]
    Lambda --> Decision{✅ 验证结果}
    Decision -->|通过| Allow[🟢 允许连接]
    Decision -->|拒绝| Deny[🔴 拒绝连接]
    
    subgraph Validation["🔍 验证步骤"]
        CertCheck[📜 证书检查]
        PolicyCheck[📋 策略验证]
        CustomLogic[⚙️ 自定义逻辑]
    end
    
    Lambda --> CertCheck
    CertCheck --> PolicyCheck
    PolicyCheck --> CustomLogic
    
    classDef device fill:#e3f2fd,stroke:#1976d2
    classDef auth fill:#fff3e0,stroke:#f57c00
    classDef result fill:#e8f5e8,stroke:#388e3c
    classDef deny fill:#ffebee,stroke:#d32f2f
    
    class Device device
    class CustomAuth,Lambda auth
    class Allow result
    class Deny deny
```

### 2. 多账户证书注册

```bash
# 在多个账户中注册同一证书
aws iot register-certificate \
    --certificate-pem file://device-cert.pem \
    --ca-certificate-pem file://ca-cert.pem \
    --set-as-active \
    --profile account1

aws iot register-certificate \
    --certificate-pem file://device-cert.pem \
    --ca-certificate-pem file://ca-cert.pem \
    --set-as-active \
    --profile account2
```

### 3. 证书轮换策略

```python
#!/usr/bin/env python3
"""
证书轮换脚本
"""

import boto3
import datetime
from botocore.exceptions import ClientError

class CertificateRotator:
    def __init__(self, region='us-east-1'):
        self.iot_client = boto3.client('iot', region_name=region)
    
    def check_certificate_expiry(self, cert_arn, days_threshold=30):
        """检查证书过期时间"""
        try:
            response = self.iot_client.describe_certificate(
                certificateId=cert_arn.split('/')[-1]
            )
            
            expiry_date = response['certificateDescription']['validity']['notAfter']
            days_left = (expiry_date.date() - datetime.date.today()).days
            
            return days_left < days_threshold, days_left
            
        except ClientError as e:
            print(f"❌ 检查证书失败: {e}")
            return False, 0
    
    def create_new_certificate(self):
        """创建新证书"""
        try:
            response = self.iot_client.create_keys_and_certificate(
                setAsActive=False  # 先不激活
            )
            
            return {
                'certificateArn': response['certificateArn'],
                'certificateId': response['certificateId'],
                'certificatePem': response['certificatePem'],
                'keyPair': response['keyPair']
            }
            
        except ClientError as e:
            print(f"❌ 创建证书失败: {e}")
            return None
    
    def rotate_certificate(self, old_cert_id, policy_name):
        """执行证书轮换"""
        # 1. 创建新证书
        new_cert = self.create_new_certificate()
        if not new_cert:
            return False
        
        try:
            # 2. 附加策略到新证书
            self.iot_client.attach_policy(
                policyName=policy_name,
                target=new_cert['certificateArn']
            )
            
            # 3. 激活新证书
            self.iot_client.update_certificate(
                certificateId=new_cert['certificateId'],
                newStatus='ACTIVE'
            )
            
            # 4. 停用旧证书
            self.iot_client.update_certificate(
                certificateId=old_cert_id,
                newStatus='INACTIVE'
            )
            
            print(f"✅ 证书轮换成功")
            print(f"🆕 新证书 ID: {new_cert['certificateId']}")
            
            return new_cert
            
        except ClientError as e:
            print(f"❌ 证书轮换失败: {e}")
            return False

# 使用示例
rotator = CertificateRotator()
needs_rotation, days_left = rotator.check_certificate_expiry('cert-arn')

if needs_rotation:
    print(f"⚠️ 证书将在 {days_left} 天后过期，开始轮换...")
    new_cert = rotator.rotate_certificate('old-cert-id', 'MyDevicePolicy')
```

## 📊 监控和故障排查

### CloudWatch 指标

```mermaid
graph TB
    subgraph Metrics["📊 关键指标"]
        Connect[🔗 连接成功率<br/>Connect.Success]
        Auth[🔐 认证失败<br/>Connect.AuthError]
        Publish[📤 消息发布<br/>PublishIn.Success]
        Subscribe[📥 消息订阅<br/>Subscribe.Success]
    end
    
    subgraph Alarms["🚨 告警配置"]
        ConnFail[❌ 连接失败率 > 5%]
        AuthFail[🚫 认证失败率 > 1%]
        HighLatency[⏱️ 消息延迟 > 1s]
    end
    
    Metrics --> Alarms
    
    classDef metrics fill:#e3f2fd,stroke:#1976d2
    classDef alarms fill:#fff3e0,stroke:#f57c00
    
    class Connect,Auth,Publish,Subscribe metrics
    class ConnFail,AuthFail,HighLatency alarms
```

### 常见问题排查

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| **连接被拒绝** | 证书未激活 | 激活证书：`aws iot update-certificate --certificate-id xxx --new-status ACTIVE` |
| **认证失败** | 证书过期 | 检查证书有效期，必要时轮换证书 |
| **权限不足** | IoT 策略配置错误 | 检查并更新 IoT 策略 |
| **TLS 握手失败** | 证书链不完整 | 确保包含完整的证书链 |
| **SNI 错误** | 未发送 SNI 扩展 | 在 TLS 配置中启用 SNI |

### 调试命令

```bash
# 测试证书连接
openssl s_client -connect your-endpoint.iot.us-east-1.amazonaws.com:8883 \
    -cert device-cert.pem \
    -key device-private.key \
    -CAfile AmazonRootCA1.pem \
    -verify_return_error

# 检查证书详情
openssl x509 -in device-cert.pem -text -noout

# 验证证书链
openssl verify -CAfile AmazonRootCA1.pem device-cert.pem

# 测试 MQTT 连接
mosquitto_pub -h your-endpoint.iot.us-east-1.amazonaws.com \
    -p 8883 \
    --cert device-cert.pem \
    --key device-private.key \
    --cafile AmazonRootCA1.pem \
    -t "test/topic" \
    -m "Hello AWS IoT"
```

## 🔗 官方文档链接

### 核心文档
- [AWS IoT Core 协议和端口映射](https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html)
- [X.509 客户端证书](https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html)
- [创建 AWS IoT 客户端证书](https://docs.aws.amazon.com/iot/latest/developerguide/device-certs-create.html)
- [MQTT 协议支持](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)

### 认证和安全
- [服务器认证](https://docs.aws.amazon.com/iot/latest/developerguide/server-authentication.html)
- [自定义客户端证书验证](https://docs.aws.amazon.com/iot/latest/developerguide/customize-client-auth.html)
- [传输安全](https://docs.aws.amazon.com/iot/latest/developerguide/transport-security.html)

### SDK 和工具
- [AWS IoT Device SDKs](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sdks.html)
- [AWS IoT CLI 参考](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/iot/index.html)

## 💡 最佳实践

### 安全建议
1. **证书管理**
   - 每个设备使用唯一证书
   - 定期轮换证书（建议每年）
   - 安全存储私钥，永不传输

2. **网络安全**
   - 使用 TLS 1.2 或更高版本
   - 启用证书固定（Certificate Pinning）
   - 实施网络分段

3. **访问控制**
   - 使用最小权限原则配置 IoT 策略
   - 基于设备身份进行细粒度授权
   - 定期审查和更新策略

### 性能优化
1. **连接管理**
   - 使用持久会话减少重连开销
   - 实施指数退避重连策略
   - 合理设置心跳间隔

2. **消息优化**
   - 使用适当的 QoS 级别
   - 压缩大消息负载
   - 批量发送非关键数据

---

**最后更新**: 2025-12-26