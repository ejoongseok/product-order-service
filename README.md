# product-order-service

Spring Boot로 상품·주문·결제 API를 TDD(인수 테스트 + 단위 테스트)로 단계별 구현한 예제 저장소입니다.

인프런 강의 **[실전! 스프링부트 상품-주문 API 개발로 알아보는 TDD](https://inf.run/rr929)** 의 실습 코드입니다.

## 기술 스택

- Java 17 · Gradle 7.6
- Spring Boot 2.7.7 (Spring Web, Spring Data JPA)
- H2 Database (인메모리)
- JUnit 5 · AssertJ · RestAssured 4.4.0

## 패키지 구성

도메인별로 포트·어댑터 구조(`adapter`, `application/port`, `application/service`, `domain`)를 분리하고, 테스트 코드는 RestAssured 기반 API 인수 테스트(`*ApiTest`, `*Steps`)와 도메인 단위 테스트로 나눴습니다.

```text
src/
├── main/java/com/example/productorderservice/
│   ├── product/    상품 등록·조회·수정 및 할인 정책(DiscountPolicy)
│   ├── order/      상품 주문 생성
│   └── payment/    결제 요청 처리(PaymentGateway)
└── test/java/com/example/productorderservice/
    ├── ApiTest.java / DatabaseCleanup.java   테스트 간 DB 초기화 픽스처
    ├── product/    ProductApiTest, ProductServiceTest, ProductTest, DiscountPolicyTest
    ├── order/      OrderApiTest, OrderTest
    └── payment/    PaymentApiTest
```

## 테스트 실행

```bash
./gradlew test
```

## 관련 링크

- 강의: [실전! 스프링부트 상품-주문 API 개발로 알아보는 TDD (인프런)](https://inf.run/rr929)
- 블로그: [ejoongseok.dev](https://ejoongseok.dev)
