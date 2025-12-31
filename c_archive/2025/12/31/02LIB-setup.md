# Liquibase 튜토리얼 - 프로젝트 설정

## 1. Gradle 의존성 추가

Liquibase를 사용하려면 먼저 프로젝트에 의존성을 추가해야 합니다.

### 1.1 build.gradle 수정

`build.gradle` 파일의 `dependencies` 섹션에 다음을 추가합니다:

```gradle
dependencies {
    // ... 기존 의존성들 ...
    
    // Liquibase 의존성 추가
    implementation 'org.liquibase:liquibase-core'
}
```

**왜 이렇게 하나요?**
- `liquibase-core`는 Spring Boot가 자동으로 인식하는 Liquibase 라이브러리입니다
- Spring Boot Starter가 자동으로 Liquibase를 설정하고 실행합니다
- 별도의 설정 코드를 작성할 필요가 없습니다

### 1.2 의존성 동기화

의존성을 추가한 후에는 Gradle이 자동으로 다운로드합니다. IDE를 사용하는 경우 동기화가 필요할 수 있습니다:

```bash
./gradlew build --refresh-dependencies
```

또는 IDE에서 Gradle 프로젝트를 새로고침합니다.

## 2. Spring Boot 설정 (application.yaml)

Spring Boot는 기본 설정으로 Liquibase를 자동 실행합니다. 하지만 명시적으로 설정하는 것이 좋습니다.

### 2.1 기본 설정

`src/main/resources/application.yaml` (또는 `application-docker.yaml`)에 다음을 추가합니다:

```yaml
spring:
  liquibase:
    change-log: classpath:db/changelog/db.changelog-master.yaml
    enabled: true
```

**설명:**
- `change-log`: 마스터 changelog 파일의 경로 (기본값이지만 명시적으로 지정)
- `enabled: true`: Liquibase 활성화 (기본값이지만 명시적으로 지정)

### 2.2 JPA DDL-Auto 설정 (중요!)

Liquibase를 사용할 때는 **반드시** JPA의 `ddl-auto`를 `validate`로 설정해야 합니다:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate  # ⚠️ 중요: update나 create-drop 사용 금지!
```

**왜 validate인가요?**
- `ddl-auto: update` 또는 `create-drop`을 사용하면 Hibernate가 자동으로 스키마를 변경합니다
- 이는 Liquibase와 충돌할 수 있습니다
- Liquibase가 "진실의 원천(Single Source of Truth)"이 되어야 합니다
- `validate`는 엔티티와 데이터베이스 스키마가 일치하는지만 확인합니다

**잘못된 설정:**
```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update  # ❌ Liquibase와 충돌!
```

**올바른 설정:**
```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate  # ✅ Liquibase만 스키마 변경
```

### 2.3 완전한 설정 예시

개발 환경(`application-docker.yaml`)의 완전한 예시:

```yaml
spring:
  application:
    name: meetings
  
  datasource:
    url: jdbc:mysql://${DB_HOST:db}:${DB_PORT:3306}/${MYSQL_DATABASE:meetings}?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Seoul
    username: ${MYSQL_USER:meetings}
    password: ${MYSQL_PASSWORD:meetingspass}
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: validate  # Liquibase 사용 시 필수
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
  
  liquibase:
    change-log: classpath:db/changelog/db.changelog-master.yaml
    enabled: true
```

## 3. Changelog 파일 구조 및 위치

### 3.1 기본 디렉토리 구조

Liquibase changelog 파일은 `src/main/resources/db/changelog/` 디렉토리에 위치합니다:

```
src/main/resources/
└── db/
    └── changelog/
        ├── db.changelog-master.yaml          # 마스터 파일
        └── v1/                               # 버전별 디렉토리 (선택사항)
            ├── 001-create-users-table.yaml
            ├── 002-add-phone-number.yaml
            └── 003-create-companies-table.yaml
```

### 3.2 파일 명명 규칙

파일명은 명확하고 일관되게 작성하는 것이 좋습니다:

**권장 형식:**
- `001-create-users-table.yaml`
- `002-add-phone-number-to-users.yaml`
- `003-create-companies-table.yaml`

**명명 규칙:**
- 숫자 접두사로 순서를 명확히 합니다 (001, 002, 003...)
- 하이픈으로 단어를 구분합니다
- 동사로 시작합니다 (create, add, modify, drop 등)
- 어떤 작업인지 명확하게 표현합니다

### 3.3 마스터 파일 생성

먼저 마스터 파일을 생성합니다:

**파일 경로:** `src/main/resources/db/changelog/db.changelog-master.yaml`

**내용:**
```yaml
databaseChangeLog:
  - include:
      file: db/changelog/v1/001-create-users-table.yaml
  # 나중에 추가할 changelog 파일들을 여기에 추가
```

처음에는 비어있을 수 있지만, 기본 구조는 만들어두는 것이 좋습니다.

## 4. 기본 디렉토리 구조 생성

프로젝트에 디렉토리를 생성합니다:

```bash
mkdir -p src/main/resources/db/changelog/v1
```

또는 IDE에서 직접 생성할 수 있습니다.

## 5. Liquibase Gradle 플러그인 설정 (선택사항)

앱 실행 없이 마이그레이션을 테스트하고 싶다면 Gradle 플러그인을 추가할 수 있습니다.

### 5.1 플러그인 추가

`build.gradle`의 `plugins` 섹션에 추가:

```gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.12'
    id 'io.spring.dependency-management' version '1.1.7'
    id 'org.liquibase.gradle' version '2.2.0'  // Liquibase Gradle 플러그인
}
```

### 5.2 플러그인 설정

`build.gradle` 하단에 설정 추가:

```gradle
liquibase {
    activities {
        main {
            changeLogFile 'src/main/resources/db/changelog/db.changelog-master.yaml'
            url 'jdbc:mysql://localhost:3306/meetings?useSSL=false&serverTimezone=Asia/Seoul'
            username 'meetings'
            password 'meetingspass'
        }
    }
}
```

**주의사항:**
- 이 설정은 개발 환경에서만 사용합니다
- 운영 환경의 데이터베이스 정보를 하드코딩하지 마세요
- 환경 변수나 별도 설정 파일을 사용하는 것이 좋습니다

### 5.3 플러그인 사용 예시

```bash
# 마이그레이션 상태 확인
./gradlew liquibaseStatus

# 마이그레이션 실행
./gradlew liquibaseUpdate

# 롤백 (1개 ChangeSet)
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=1
```

**참고:** 이 플러그인은 선택사항입니다. Spring Boot가 자동으로 실행하므로 필수는 아닙니다.

## 6. 설정 확인

설정이 제대로 되었는지 확인하는 방법:

### 6.1 앱 실행 테스트

애플리케이션을 실행하면 Liquibase가 자동으로 실행됩니다:

```bash
./gradlew bootRun
```

**정상 실행 시 로그:**
```
Liquibase: Reading changelog file: db/changelog/db.changelog-master.yaml
Liquibase: Successfully acquired change log lock
Liquibase: Creating database history table with name: DATABASECHANGELOG
Liquibase: Reading from database history table: DATABASECHANGELOG
Liquibase: Successfully released change log lock
```

**오류 발생 시:**
- changelog 파일 경로가 올바른지 확인
- YAML 문법 오류가 없는지 확인
- 데이터베이스 연결이 정상인지 확인

### 6.2 데이터베이스 확인

데이터베이스에 다음 테이블이 생성되었는지 확인:

```sql
SHOW TABLES LIKE 'DATABASECHANGELOG%';
```

예상 결과:
- `DATABASECHANGELOG`: 적용된 ChangeSet 이력
- `DATABASECHANGELOGLOCK`: Liquibase 실행 잠금 (동시 실행 방지)

## 7. 정리

이번 장에서는 Liquibase를 프로젝트에 설정하는 방법을 배웠습니다:

1. **Gradle 의존성 추가**: `liquibase-core` 추가
2. **Spring Boot 설정**: `application.yaml`에 Liquibase 설정 추가
3. **JPA 설정**: `ddl-auto: validate`로 설정 (중요!)
4. **디렉토리 구조**: `src/main/resources/db/changelog/` 생성
5. **마스터 파일**: `db.changelog-master.yaml` 생성
6. **Gradle 플러그인**: 선택사항이지만 유용함

**핵심 포인트:**
- `ddl-auto: validate`는 반드시 설정해야 합니다
- changelog 파일은 `src/main/resources/db/changelog/`에 위치합니다
- Spring Boot가 앱 시작 시 자동으로 Liquibase를 실행합니다

다음 장에서는 실제로 테이블을 생성하는 ChangeSet을 작성해보겠습니다.
