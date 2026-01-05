# gRPC Proto Definitions

Kotlin Spring 프로젝트에서 사용하기 위한 Protocol Buffers 정의 파일입니다.

## 📁 프로젝트 구조

```
proto/
├── order/
│   └── order.proto       # 주문 서비스 정의
└── wallet/
    └── wallet.proto      # 지갑 서비스 정의
```

## 📋 서비스 개요

### Order Service
주문 정보를 조회하는 서비스입니다.

**RPC Methods:**
- `FindOrder` - 주문 ID와 사용자 ID를 기반으로 주문 정보를 조회합니다.

**Request:**
- `orderId` - 주문 ID
- `userId` - 사용자 ID

**Response:**
- `orderId` - 주문 ID
- `aggregateId` - 집계 ID
- `userId` - 사용자 ID
- `amount` - 주문 금액
- `status` - 주문 상태 (CREATED, PAID, FAILED)
- `exists` - 주문 존재 여부
- `message` - 응답 메시지

### Wallet Service
지갑 잔액을 차감하는 서비스입니다.

**RPC Methods:**
- `DecreaseWallet` - 주문 결제를 위해 지갑 잔액을 차감합니다.

**Request:**
- `orderId` - 주문 ID
- `userId` - 사용자 ID
- `amount` - 차감할 금액

**Response:**
- `orderId` - 주문 ID
- `userId` - 사용자 ID
- `requestedAmount` - 요청한 금액
- `paymentResult` - 결제 결과 (SUCCEED, INSUFFICIENT_BALANCE, INVALID_PAYMENT, FAILED)
- `beforeBalance` - 차감 전 잔액
- `afterBalance` - 차감 후 잔액
- `success` - 성공 여부
- `message` - 응답 메시지

## 🛠️ 사용 방법

### 1. Proto 파일 컴파일

Kotlin Spring 프로젝트에서 gRPC 코드를 생성하려면 다음과 같은 플러그인과 의존성이 필요합니다:

#### Gradle 설정 예시

```kotlin
plugins {
    id("com.google.protobuf") version "0.9.4"
    id("org.springframework.boot") version "3.x.x"
    kotlin("jvm") version "1.9.x"
}

dependencies {
    implementation("io.grpc:grpc-stub:1.59.0")
    implementation("io.grpc:grpc-protobuf:1.59.0")
    implementation("io.grpc:grpc-netty-shaded:1.59.0")
    implementation("net.devh:grpc-spring-boot-starter:2.15.0.RELEASE")
    implementation("net.devh:grpc-server-spring-boot-starter:2.15.0.RELEASE")
    implementation("net.devh:grpc-client-spring-boot-starter:2.15.0.RELEASE")
}

protobuf {
    protoc {
        artifact = "com.google.protobuf:protoc:3.25.1"
    }
    plugins {
        create("grpc") {
            artifact = "io.grpc:protoc-gen-grpc-java:1.59.0"
        }
    }
    generateProtoTasks {
        all().forEach { task ->
            task.plugins {
                create("grpc")
            }
        }
    }
}
```

### 2. Proto 파일 생성 위치 설정

생성된 Java/Kotlin 파일은 다음과 같은 패키지로 생성됩니다:

- **Order Service**: `com.example.order.grpc`
- **Wallet Service**: `com.example.wallet.grpc`

### 3. 코드 생성

```bash
./gradlew generateProto
```

생성된 코드는 `build/generated/source/proto/main/java` 디렉토리에 위치합니다.

## 📝 Java Package 옵션

모든 proto 파일은 다음 옵션을 사용합니다:

```protobuf
option java_multiple_files = true;
option java_package = "com.example.{service}.grpc";
option java_outer_classname = "{Service}Proto";
```

이 설정으로 인해 각 메시지와 서비스가 별도의 파일로 생성되며, Java/Kotlin 프로젝트에서 더 쉽게 사용할 수 있습니다.

## 🔧 서버 구현 예시

```kotlin
@GrpcService
class OrderServiceImpl : OrderServiceGrpcKt.OrderServiceCoroutineImplBase() {
    override suspend fun findOrder(request: FindOrderRequest): FindOrderResponse {
        // 주문 조회 로직 구현
        return FindOrderResponse.newBuilder()
            .setOrderId(request.orderId)
            .setUserId(request.userId)
            .setExists(true)
            .setStatus(OrderStatus.PAID)
            .build()
    }
}
```

## 📚 참고 자료

- [gRPC 공식 문서](https://grpc.io/docs/)
- [Protocol Buffers 가이드](https://protobuf.dev/)
- [Spring Boot gRPC Starter](https://github.com/yidongnan/grpc-spring-boot-starter)

## 📄 라이선스

이 프로젝트는 내부 사용을 위한 프로토타입 프로젝트입니다.
