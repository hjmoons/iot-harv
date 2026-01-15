# IoT Harvestor

> OneM2M 표준 기반 IoT 센서 데이터 수집 시스템

IoT 센서로부터 발생하는 데이터를 실시간으로 수집하는 Spring Boot 애플리케이션입니다.
MQTT 프로토콜로 센서 데이터를 수신하고, Apache Kafka를 통해 데이터를 전달하며, REST API로 수집기를 동적으로 관리할 수 있습니다.

## 주요 기능

- **MQTT 기반 데이터 수집**: OneM2M 표준을 따르는 IoT 센서로부터 MQTT 프로토콜로 데이터 수신
- **Kafka 메시지 브로커 연동**: 수집된 데이터를 Kafka를 통해 다른 시스템으로 전달
- **UMF 포맷 변환**: IoT 데이터를 UMF(Unified Message Format) 형식으로 변환
- **REST API 제공**: 하베스터 생성, 시작, 중지, 삭제 등을 API로 제어
- **다중 하베스터 관리**: 여러 개의 하베스터를 동시에 실행하고 독립적으로 관리
- **Swagger UI**: API 문서화 및 테스트 인터페이스 제공

## 시스템 구조

<p align="center"><img src="img/structure.png"></p>

### 데이터 흐름

```
IoT 센서 (MQTT)
    ↓
MQTT Subscriber (구독)
    ↓
Kafka Producer (subscriber topic)
    ↓
Data Saver (소비 및 변환)
    ↓
Kafka Producer (destination topic)
    ↓
외부 시스템
```

### 주요 컴포넌트

#### 1. MQTT Subscriber
- MQTT 브로커에 연결하여 지정된 토픽을 구독
- 센서에서 발생하는 실시간 데이터를 수신
- 수신한 데이터를 Kafka로 전달

#### 2. Data Saver
- Kafka에서 데이터를 소비하는 쓰레드 기반 컴포넌트
- IoT 데이터를 UMF(Unified Message Format) 형식으로 변환
- 변환된 데이터를 Kafka destination topic으로 재전송

#### 3. Harvest Component
- 여러 개의 하베스터 인스턴스를 관리
- 각 하베스터를 고유한 ID로 식별하고 HashMap으로 관리
- 하베스터의 시작, 중지, 삭제 등의 생명주기 관리

## 기술 스택

- **Framework**: Spring Boot 2.3.2
- **Language**: Java 8
- **Database**: MariaDB + Spring Data JPA
- **Messaging**:
  - Apache Kafka 2.3.2
  - Eclipse Paho MQTT Client 1.2.0
- **API Documentation**: Swagger 2.9.2
- **Utilities**: Lombok, JSON

## 프로젝트 구조

```
src/main/java/knu/intra/
├── HarvestorMain.java                  # Spring Boot 메인 클래스
├── api/                                # REST API 레이어
│   ├── HarvController.java             # 하베스터 관리 API
│   ├── Harv.java                       # 하베스터 Entity (JPA)
│   ├── HarvRepository.java             # Repository 인터페이스
│   └── SwaggerConfig.java              # Swagger 설정
└── harvestor/                          # 하베스터 모듈
    ├── HarvestComponent.java           # 하베스터 관리 컴포넌트
    ├── kafka/
    │   ├── Producer.java               # Kafka Producer
    │   └── Consumer.java               # Kafka Consumer
    └── module/
        ├── Harvestor.java              # 하베스터 메인 클래스
        ├── MqttSubscriber.java         # MQTT 구독자
        └── DataSaver.java              # 데이터 저장 처리기
```

## REST API

### 하베스터 설정 등록
```http
POST /iot/set
```
**Parameters:**
- `mqttBroker`: MQTT 브로커 주소
- `mqttTopic`: 구독할 MQTT 토픽
- `clientId`: MQTT 클라이언트 ID
- `resourceId`: 리소스 ID
- `distributionId`: 배포 ID
- `userId`: 사용자 ID
- `harvName`: 하베스터 이름

### 하베스터 조회
```http
GET /iot/get?harvestId={harvestId}
```

### 하베스터 목록 조회
```http
GET /iot/list
```

### 하베스터 설정 수정
```http
POST /iot/update
```

### 하베스터 삭제
```http
DELETE /iot/del?harvestId={harvestId}
```

### 하베스터 시작
```http
POST /iot/start?harvestId={harvestId}
```

### 하베스터 중지
```http
POST /iot/stop?harvestId={harvestId}
```

## 환경 설정

### 1. 필수 인프라

실행을 위해 다음 시스템이 필요합니다:
- **MariaDB**: 하베스터 설정 정보 저장
- **Apache Kafka** (+ Zookeeper): 메시지 브로커
- **MQTT Broker** (예: Mosquitto): IoT 센서 데이터 수신

### 2. application.properties

`src/main/resources/application.properties` 파일을 수정하여 환경을 설정합니다.

```properties
# MariaDB 설정
spring.datasource.driverClassName=org.mariadb.jdbc.Driver
spring.datasource.url=jdbc:mariadb://localhost:3306/iot_harvestor
spring.datasource.username=root
spring.datasource.password=your_password

# JPA DB Create Mode (create, create-drop, update, validate, none)
spring.jpa.hibernate.ddl-auto=update

# Kafka 설정
spring.kafka.broker=localhost:9092
spring.kafka.topic.subscriber=iot-subscriber-topic
spring.kafka.topic.destination=iot-destination-topic

# 서버 포트
server.port=8080
```

### 3. 빌드 및 실행

```bash
# Maven 빌드
./mvnw clean package

# 실행
java -jar target/intraharvesting-0.0.1-SNAPSHOT.jar
```

### 4. Swagger UI 접속

애플리케이션 실행 후 브라우저에서 접속:
```
http://localhost:8080/swagger-ui.html
```

## 사용 예시

### 1. 하베스터 등록
```bash
curl -X POST "http://localhost:8080/iot/set" \
  -d "mqttBroker=tcp://localhost:1883" \
  -d "mqttTopic=/sensors/temperature" \
  -d "clientId=harvester-001" \
  -d "resourceId=sensor-001" \
  -d "distributionId=dist-001" \
  -d "userId=user-001" \
  -d "harvName=Temperature Sensor Harvester"
```

### 2. 하베스터 시작
```bash
curl -X POST "http://localhost:8080/iot/start?harvestId={받은 harvestId}"
```

### 3. 하베스터 중지
```bash
curl -X POST "http://localhost:8080/iot/stop?harvestId={harvestId}"
```

## 라이선스

이 프로젝트는 교육 및 연구 목적으로 개발되었습니다.

## 참고

- [OneM2M Standards](https://www.onem2m.org/)
- [Eclipse Paho MQTT](https://www.eclipse.org/paho/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
