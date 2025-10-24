# Sleuth Customer Service ⚡

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2024.0.2-blue.svg)](https://spring.io/projects/spring-cloud)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 服務介紹

Sleuth Customer Service 是一個整合了分散式鏈路追蹤功能的咖啡店客戶服務，負責處理客戶訂單的建立、查詢和管理。本服務展示了如何在微服務架構中實現完整的客戶端功能，包括跨服務調用、熔斷器保護、訊息佇列整合，以及完整的鏈路追蹤能力。

> 💡 **為什麼選擇此服務？**
> - 完整的客戶端微服務實作範例
> - 整合Resilience4j熔斷器與容錯處理
> - 支援OpenFeign服務間調用
> - 提供完整的鏈路追蹤與監控功能

### 🎯 服務特色

- **分散式鏈路追蹤** - 整合Micrometer Tracing與Zipkin完整追蹤
- **服務間調用** - 使用OpenFeign實現聲明式HTTP客戶端
- **熔斷器保護** - 整合Resilience4j提供容錯與降級機制
- **訊息驅動** - 支援RabbitMQ事件驅動架構
- **負載均衡** - 整合Spring Cloud LoadBalancer

## 技術棧

### 核心框架
- **Spring Boot 3.4.5** - 應用程式基礎框架
- **Spring Cloud 2024.0.2** - 微服務架構支援
- **Spring Cloud OpenFeign** - 聲明式HTTP客戶端

### 微服務組件
- **Spring Cloud Consul Discovery** - 服務註冊與發現
- **Spring Cloud LoadBalancer** - 客戶端負載均衡
- **Spring Cloud Stream Rabbit** - 訊息驅動架構
- **Micrometer Tracing** - 分散式鏈路追蹤
- **Resilience4j** - 熔斷器與容錯處理

### 資料存儲與中間件
- **RabbitMQ** - 訊息佇列事件處理
- **Consul** - 服務註冊與發現
- **Zipkin** - 鏈路追蹤資料收集

### 開發工具與輔助
- **Lombok** - 程式碼生成工具
- **Joda Money** - 貨幣金額處理
- **Jackson** - JSON序列化框架
- **Apache Commons Lang3** - 常用工具庫
- **Apache HttpClient5** - HTTP客戶端實現

## 服務架構

```
sleuth-customer-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/springbucks/customer/
│   │   │       ├── config/           # 配置類與Feign配置
│   │   │       ├── controller/       # REST控制器
│   │   │       ├── integration/      # 外部服務整合
│   │   │       ├── model/           # 資料模型
│   │   │       ├── support/         # 輔助工具類
│   │   │       └── CustomerServiceApplication.java
│   │   └── resources/
│   │       └── application.properties    # 應用配置
│   └── test/
├── pom.xml                          # Maven依賴管理
└── README.md                        # 服務說明文件
```

## 快速開始

### 前置需求
- **Java 21** 或更高版本
- **Maven 3.6+** 建置工具
- **Docker** 容器運行環境
- **RabbitMQ** 訊息佇列
- **Consul** 服務註冊中心
- **Zipkin** 鏈路追蹤服務
- **Waiter Service** - 依賴的後端服務

### 環境準備

1. **啟動依賴服務：**
```bash
# 啟動RabbitMQ訊息佇列
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=spring \
  -e RABBITMQ_DEFAULT_PASS=spring \
  rabbitmq:3-management

# 啟動Consul服務註冊中心
docker run -d --name consul -p 8500:8500 consul:latest

# 啟動Zipkin鏈路追蹤
docker run -d --name zipkin -p 9411:9411 openzipkin/zipkin:latest
```

2. **啟動依賴的Waiter Service：**
```bash
# 在另一個終端視窗啟動Waiter Service
cd "Chapter 16 服務鏈路追蹤/sleuth-waiter-service"
mvn spring-boot:run
```

### 安裝與執行

1. **編譯專案：**
```bash
cd "Chapter 16 服務鏈路追蹤/sleuth-customer-service"
mvn clean compile
```

2. **執行服務：**
```bash
mvn spring-boot:run
```

3. **驗證服務啟動：**
```bash
# 檢查服務健康狀態
curl http://localhost:8090/actuator/health

# 測試訂單建立
curl -X POST http://localhost:8090/orders \
  -H "Content-Type: application/json" \
  -d '{"items":["americano"], "customer": "風清雲談"}'
```

## 進階說明

### 環境變數配置
```properties
# Consul服務發現設定
CONSUL_HOST=localhost
CONSUL_PORT=8500

# RabbitMQ訊息佇列設定
RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=spring
RABBITMQ_PASSWORD=spring

# Zipkin鏈路追蹤設定
ZIPKIN_ENDPOINT=http://localhost:9411/api/v2/spans
TRACING_SAMPLING_PROBABILITY=1.0

# 服務名稱設定
CUSTOMER_NAME=spring-8090
```

### 重要配置說明
```properties
# application.properties 主要設定
spring.application.name=sleuth-customer-service
server.port=8090
customer.name=${CUSTOMER_NAME}

# 鏈路追蹤配置
management.tracing.enabled=true
management.zipkin.tracing.endpoint=${ZIPKIN_ENDPOINT}
management.tracing.sampling.probability=${TRACING_SAMPLING_PROBABILITY}

# 服務發現配置
spring.cloud.consul.host=${CONSUL_HOST}
spring.cloud.consul.port=${CONSUL_PORT}

# Feign客戶端配置
feign.client.config.default.connect-timeout=500
feign.client.config.default.read-timeout=500

# 熔斷器配置
resilience4j.circuitbreaker.instances.order.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.order.wait-duration-in-open-state=5000
```

### API端點說明

| 端點 | 方法 | 說明 | 範例 |
|------|------|------|------|
| `/orders` | GET | 取得所有訂單 | `GET /orders` |
| `/orders` | POST | 建立新訂單 | `POST /orders` |
| `/orders/{id}` | GET | 取得特定訂單 | `GET /orders/1` |
| `/orders/{id}` | PUT | 更新訂單狀態 | `PUT /orders/1` |
| `/actuator/health` | GET | 服務健康檢查 | `GET /actuator/health` |
| `/actuator/metrics` | GET | 服務指標監控 | `GET /actuator/metrics` |

### 請求範例

1. **建立訂單：**
```bash
curl -X POST http://localhost:8090/orders \
  -H "Content-Type: application/json" \
  -d '{
    "items": ["americano", "latte"],
    "customer": "風清雲談"
  }'
```

2. **查詢訂單：**
```bash
curl http://localhost:8090/orders/1
```

3. **更新訂單狀態：**
```bash
curl -X PUT http://localhost:8090/orders/1 \
  -H "Content-Type: application/json" \
  -d '{"state": "READY"}'
```

## 熔斷器配置

### Resilience4j配置說明
```properties
# 訂單服務熔斷器配置
resilience4j.circuitbreaker.instances.order.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.order.wait-duration-in-open-state=5000
resilience4j.circuitbreaker.instances.order.ring-buffer-size-in-closed-state=5
resilience4j.circuitbreaker.instances.order.ring-buffer-size-in-half-open-state=3

# 菜單服務熔斷器配置
resilience4j.circuitbreaker.instances.menu.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.menu.wait-duration-in-open-state=5000
resilience4j.circuitbreaker.instances.menu.ring-buffer-size-in-closed-state=5

# 艙壁模式配置
resilience4j.bulkhead.instances.order.max-concurrent-calls=1
resilience4j.bulkhead.instances.order.max-wait-time=5
resilience4j.bulkhead.instances.menu.max-concurrent-call=5
```

### 熔斷器狀態監控
```bash
# 查看熔斷器狀態
curl http://localhost:8090/actuator/circuitbreakers

# 查看艙壁狀態
curl http://localhost:8090/actuator/bulkheads
```

## 鏈路追蹤功能

### 追蹤特性
- **自動追蹤** - 所有HTTP請求和服務間調用自動追蹤
- **跨服務追蹤** - 與Waiter Service的完整調用鏈路追蹤
- **訊息追蹤** - RabbitMQ訊息事件的鏈路傳遞
- **熔斷器追蹤** - Resilience4j熔斷器操作的追蹤

### 追蹤日誌格式
```
INFO [sleuth-customer-service,1234567890abcdef,1234567890abcdef] - 開始建立訂單
DEBUG [sleuth-customer-service,1234567890abcdef,1234567890abcdef] - 呼叫Waiter Service
INFO [sleuth-customer-service,1234567890abcdef,1234567890abcdef] - 訂單建立完成
```

### Zipkin查詢範例
```bash
# 查詢Customer Service的追蹤資料
curl "http://localhost:9411/api/v2/traces?serviceName=sleuth-customer-service"

# 查詢特定Trace ID
curl "http://localhost:9411/api/v2/traces/1234567890abcdef"
```

## 服務間整合

### OpenFeign客戶端
- **CoffeeService** - 咖啡菜單服務客戶端
- **CoffeeOrderService** - 咖啡訂單服務客戶端
- **Waiter** - 服務員服務客戶端

### 服務發現與負載均衡
- 自動從Consul發現Waiter Service實例
- 使用Spring Cloud LoadBalancer進行負載均衡
- 支援服務健康檢查與故障轉移

### 訊息佇列整合
- **訂單通知** - 透過RabbitMQ接收訂單狀態更新
- **事件驅動** - 支援異步事件處理
- **訊息可靠性** - 確保訊息不遺失

## 監控與可觀測性

### 健康檢查端點
- **健康狀態** - `/actuator/health`
- **應用資訊** - `/actuator/info`
- **指標監控** - `/actuator/metrics`
- **追蹤資訊** - `/actuator/tracing`

### 重要指標
- **JVM記憶體使用** - `jvm.memory.used`
- **HTTP請求計數** - `http.server.requests`
- **熔斷器狀態** - `resilience4j.circuitbreaker.calls`
- **RabbitMQ訊息處理** - `rabbitmq.consumer.count`

## 注意事項與最佳實踐

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 服務調用 | 超時時間設定 | 設定適當的連接和讀取超時時間 |
| 熔斷器 | 故障閾值配置 | 根據實際業務場景調整故障率閾值 |
| 訊息處理 | 事務一致性 | 確保訂單狀態的一致性更新 |
| 鏈路追蹤 | 採樣比例 | 生產環境建議0.1，開發環境可設1.0 |

### 🔒 最佳實踐指南

- **程式碼註解** - 在重要的業務邏輯處添加清楚的中文註解，特別是服務間調用和熔斷器相關的程式碼
- **錯誤處理** - 實現完善的異常處理和降級策略
- **配置外部化** - 將服務發現、熔斷器參數等配置外部化
- **監控告警** - 設定關鍵指標的監控告警閾值
- **測試覆蓋** - 撰寫整合測試驗證服務間調用正確性

## 故障排查

### 常見問題

1. **無法發現Waiter Service**
   ```bash
   # 檢查Consul中的服務註冊
   curl http://localhost:8500/v1/catalog/services
   
   # 檢查服務健康狀態
   curl http://localhost:8500/v1/health/service/sleuth-waiter-service
   ```

2. **熔斷器頻繁開啟**
   ```bash
   # 檢查熔斷器狀態
   curl http://localhost:8090/actuator/circuitbreakers
   
   # 檢查Waiter Service健康狀態
   curl http://localhost:8080/actuator/health
   ```

3. **訊息佇列連線失敗**
   ```bash
   # 檢查RabbitMQ管理介面
   # 訪問 http://localhost:15672
   # 帳號: spring, 密碼: spring
   ```

## 相關服務

- **Waiter Service** - 服務員服務，處理咖啡訂單
- **Barista Service** - 咖啡師服務，製作咖啡
- **Consul** - 服務註冊與發現中心
- **Zipkin** - 鏈路追蹤服務

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2025年9月**  
**👨‍💻 維護者：風清雲談團隊**
