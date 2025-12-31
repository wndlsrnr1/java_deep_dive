# Liquibase 튜토리얼 - 고급 주제 및 베스트 프랙티스

## 1. Preconditions (사전 조건)

**Precondition**은 ChangeSet을 실행하기 전에 확인하는 조건입니다. 조건이 맞지 않으면 ChangeSet을 실행하지 않습니다.

### 1.1 기본 사용법

```yaml
databaseChangeLog:
  - changeSet:
      id: 027-add-column-if-not-exists
      author: developer
      preConditions:
        - onFail: MARK_RAN
        - not:
            - columnExists:
                tableName: users
                columnName: phone_number
      changes:
        - addColumn:
            tableName: users
            columns:
              - column:
                  name: phone_number
                  type: VARCHAR(20)
```

**설명:**
- `preConditions`: 사전 조건 목록
- `onFail: MARK_RAN`: 조건이 맞지 않으면 실행하지 않고 "실행됨"으로 표시
- `not`: 조건을 반전 (컬럼이 없을 때만 실행)
- `columnExists`: 컬럼 존재 여부 확인

### 1.2 자주 사용하는 Precondition

**테이블 존재 확인:**
```yaml
preConditions:
  - onFail: MARK_RAN
  - tableExists:
      tableName: users
```

**컬럼 존재 확인:**
```yaml
preConditions:
  - onFail: MARK_RAN
  - columnExists:
      tableName: users
      columnName: phone_number
```

**인덱스 존재 확인:**
```yaml
preConditions:
  - onFail: MARK_RAN
  - indexExists:
      tableName: users
      indexName: idx_users_email
```

**SQL 결과 확인:**
```yaml
preConditions:
  - onFail: MARK_RAN
  - sqlCheck:
      expectedResult: 0
      sql: SELECT COUNT(*) FROM users WHERE email = 'admin@example.com'
```

### 1.3 onFail 옵션

- `HALT`: 조건이 맞지 않으면 중단 (기본값)
- `MARK_RAN`: 조건이 맞지 않으면 실행하지 않고 "실행됨"으로 표시
- `WARN`: 조건이 맞지 않아도 경고만 출력하고 계속 진행
- `CONTINUE`: 조건이 맞지 않아도 계속 진행

**권장:**
- 대부분의 경우 `MARK_RAN`을 사용합니다
- 중요한 변경은 `HALT`를 사용합니다

## 2. Contexts (환경별 실행)

**Context**는 특정 환경에서만 ChangeSet을 실행하도록 제어합니다.

### 2.1 기본 사용법

```yaml
databaseChangeLog:
  - changeSet:
      id: 028-dev-only-change
      author: developer
      context: dev
      changes:
        - insert:
            tableName: users
            columns:
              - column:
                  name: email
                  value: dev@example.com
```

**설명:**
- `context: dev`: "dev" 컨텍스트에서만 실행
- 애플리케이션 설정에서 컨텍스트를 지정합니다

### 2.2 application.yaml 설정

```yaml
spring:
  liquibase:
    contexts: dev,test
```

**설명:**
- `contexts: dev,test`: "dev" 또는 "test" 컨텍스트의 ChangeSet만 실행
- 운영 환경에서는 설정하지 않거나 다른 값을 사용합니다

### 2.3 여러 컨텍스트

```yaml
- changeSet:
    id: 029-multi-context
    author: developer
    context: dev,test,staging
    changes:
      # ...
```

**설명:**
- 여러 컨텍스트를 쉼표로 구분합니다
- 하나라도 일치하면 실행됩니다

### 2.4 컨텍스트 제외

```yaml
- changeSet:
    id: 030-exclude-prod
    author: developer
    context: !prod
    changes:
      # ...
```

**설명:**
- `!prod`: "prod" 컨텍스트가 아닐 때만 실행
- 개발/테스트 환경에서만 실행됩니다

### 2.5 사용 시나리오

**개발 환경 전용 데이터:**
```yaml
- changeSet:
    id: 031-dev-seed-data
    author: developer
    context: dev
    changes:
      - loadData:
          file: db/changelog/data/dev-seed.csv
          tableName: users
```

**테스트 환경 전용 설정:**
```yaml
- changeSet:
    id: 032-test-config
    author: developer
    context: test
    changes:
      - sql:
          sql: UPDATE settings SET value = 'test' WHERE key = 'environment'
```

## 3. Labels (태그 기반 실행)

**Label**은 ChangeSet에 태그를 붙여서 선택적으로 실행할 수 있게 합니다.

### 3.1 기본 사용법

```yaml
databaseChangeLog:
  - changeSet:
      id: 033-feature-a
      author: developer
      labels: feature-a,beta
      changes:
        - addColumn:
            tableName: users
            columns:
              - column:
                  name: feature_a_field
                  type: VARCHAR(100)
```

**설명:**
- `labels: feature-a,beta`: "feature-a" 또는 "beta" 레이블이 있는 ChangeSet만 실행
- 애플리케이션 설정에서 레이블을 지정합니다

### 3.2 application.yaml 설정

```yaml
spring:
  liquibase:
    default-schema: meetings
    change-log: classpath:db/changelog/db.changelog-master.yaml
    labels: feature-a
```

**설명:**
- `labels: feature-a`: "feature-a" 레이블이 있는 ChangeSet만 실행
- 여러 레이블은 쉼표로 구분합니다

### 3.3 Context vs Label

**Context:**
- 환경별 실행 (dev, test, prod)
- 주로 환경에 따라 다른 동작을 할 때 사용

**Label:**
- 기능별 실행 (feature-a, feature-b)
- 주로 기능 플래그나 선택적 기능을 배포할 때 사용

## 4. ChangeSet ID와 Author 관리

### 4.1 ChangeSet ID 규칙

**일관된 명명 규칙 사용:**
```
{순서번호}-{동사}-{대상}-{설명}
```

**예시:**
- `001-create-users-table`
- `002-add-phone-number-to-users`
- `003-create-companies-table`

**장점:**
- 순서가 명확합니다
- 파일명과 일치시킬 수 있습니다
- 검색하기 쉽습니다

### 4.2 Author 관리

**개인 이름 사용:**
```yaml
- changeSet:
    id: 025-add-description
    author: john
```

**팀 이름 사용:**
```yaml
- changeSet:
    id: 025-add-description
    author: backend-team
```

**권장:**
- 팀 프로젝트에서는 실제 이름을 사용하는 것이 좋습니다
- 누가 작성했는지 추적할 수 있습니다

### 4.3 ChangeSet ID 중복 방지

**문제:**
- 같은 ID가 여러 번 사용되면 에러가 발생합니다
- 파일을 복사할 때 주의해야 합니다

**해결:**
- 파일명과 ChangeSet ID를 일치시킵니다
- 순서 번호를 사용하여 중복을 방지합니다

## 5. ddl-auto=validate 설정의 중요성

### 5.1 왜 validate인가?

Liquibase를 사용할 때는 **반드시** `ddl-auto: validate`로 설정해야 합니다:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate  # ⚠️ 필수!
```

**이유:**
- `ddl-auto: update` 또는 `create-drop`을 사용하면 Hibernate가 자동으로 스키마를 변경합니다
- 이는 Liquibase와 충돌할 수 있습니다
- Liquibase가 "진실의 원천(Single Source of Truth)"이 되어야 합니다

### 5.2 validate의 역할

`validate`는 다음을 확인합니다:
- 엔티티의 필드와 데이터베이스 컬럼이 일치하는가?
- 데이터 타입이 맞는가?
- 제약조건이 일치하는가?

**불일치 시:**
- 애플리케이션이 시작되지 않습니다
- 오류 메시지가 표시됩니다

### 5.3 다른 옵션과의 비교

| 옵션 | 설명 | Liquibase 사용 시 |
|------|------|-------------------|
| `none` | 아무 작업도 하지 않음 | ✅ 사용 가능 |
| `validate` | 일치 여부만 확인 | ✅ **권장** |
| `update` | 자동으로 스키마 변경 | ❌ **사용 금지** |
| `create` | 시작 시 스키마 생성 | ❌ 사용 금지 |
| `create-drop` | 시작 시 생성, 종료 시 삭제 | ❌ 사용 금지 |

## 6. ChangeSet ID 중복 방지

### 6.1 문제 상황

같은 ID가 여러 번 사용되면:

```
liquibase.exception.DatabaseException: Duplicate entry '001-create-users-table'
```

### 6.2 해결 방법

**방법 1: 순서 번호 사용**
```yaml
# 파일: 001-create-users-table.yaml
- changeSet:
    id: 001-create-users-table

# 파일: 002-add-phone-number.yaml
- changeSet:
    id: 002-add-phone-number
```

**방법 2: 파일명과 ID 일치**
- 파일명: `001-create-users-table.yaml`
- ChangeSet ID: `001-create-users-table`

**방법 3: UUID 사용 (비권장)**
```yaml
- changeSet:
    id: 550e8400-e29b-41d4-a716-446655440000
```
- 가독성이 떨어집니다
- 순서를 알 수 없습니다

## 7. 롤백 가능한 변경 작성

### 7.1 항상 롤백을 정의하세요

가능한 모든 ChangeSet에 롤백을 정의합니다:

```yaml
- changeSet:
    id: 003-add-phone-number
    author: developer
    changes:
      - addColumn:
          tableName: users
          columns:
            - column:
                name: phone_number
                type: VARCHAR(20)
    rollback:
      - dropColumn:
          tableName: users
          columnName: phone_number
```

### 7.2 롤백이 어려운 경우

**데이터 삭제:**
```yaml
rollback:
  - sql:
      sql: |
        -- ⚠️ 롤백 불가능: 삭제된 데이터는 복구할 수 없습니다
        -- 컬럼만 다시 생성
        ALTER TABLE users ADD COLUMN phone_number VARCHAR(20) NULL
```

**복잡한 데이터 변환:**
```yaml
rollback:
  - sql:
      sql: |
        -- ⚠️ 정확한 롤백 불가능
        -- 백업에서 복구해야 함
```

## 8. 운영 환경 배포 전 검증

### 8.1 체크리스트

배포 전에 확인해야 할 사항:

- [ ] 모든 ChangeSet이 테스트 환경에서 정상 동작하는가?
- [ ] 롤백 방법이 정의되어 있는가?
- [ ] 데이터 손실 가능성이 있는가?
- [ ] Precondition이 적절히 설정되어 있는가?
- [ ] Context/Label이 올바르게 설정되어 있는가?
- [ ] ChangeSet ID가 중복되지 않는가?
- [ ] `ddl-auto: validate`로 설정되어 있는가?

### 8.2 검증 방법

**1. 스테이징 환경 테스트:**
```bash
SPRING_PROFILES_ACTIVE=staging ./gradlew bootRun
```

**2. Changelog 검증:**
```bash
./gradlew liquibaseValidate
```

**3. 상태 확인:**
```bash
./gradlew liquibaseStatus
```

**4. Dry-run (가능한 경우):**
- 일부 데이터베이스는 dry-run을 지원합니다
- 실제 변경 없이 실행 계획만 확인합니다

## 9. 성능 최적화 팁

### 9.1 대량 데이터 처리

**배치 처리:**
```yaml
- changeSet:
    id: 034-batch-update
    author: developer
    changes:
      - sql:
          sql: |
            UPDATE users 
            SET type = 'USER' 
            WHERE type IS NULL
            LIMIT 1000
```

**여러 ChangeSet으로 분리:**
```yaml
# 034-batch-update-1.yaml
- changeSet:
    id: 034-batch-update-1
    changes:
      - update:
          tableName: users
          where: id BETWEEN 1 AND 1000

# 035-batch-update-2.yaml
- changeSet:
    id: 035-batch-update-2
    changes:
      - update:
          tableName: users
          where: id BETWEEN 1001 AND 2000
```

### 9.2 인덱스 생성 최적화

**대량 데이터 삽입 전 인덱스 삭제:**
```yaml
- changeSet:
    id: 036-optimize-insert
    author: developer
    changes:
      - dropIndex:
          indexName: idx_users_email
          tableName: users
      - loadData:
          file: db/changelog/data/users.csv
          tableName: users
      - createIndex:
          indexName: idx_users_email
          tableName: users
          columns:
            - column:
                name: email
```

**설명:**
- 인덱스가 있으면 INSERT가 느려집니다
- 데이터 삽입 후 인덱스를 다시 생성하는 것이 빠를 수 있습니다

### 9.3 트랜잭션 관리

**ChangeSet은 기본적으로 트랜잭션으로 실행됩니다:**
- 성공하면 커밋
- 실패하면 롤백

**주의사항:**
- 대량 데이터 처리는 트랜잭션이 길어질 수 있습니다
- 필요시 여러 ChangeSet으로 분리합니다

## 10. 정리

이번 장에서는 고급 주제와 베스트 프랙티스를 다뤘습니다:

1. **Preconditions**: ChangeSet 실행 전 조건 확인
2. **Contexts**: 환경별 실행 제어
3. **Labels**: 태그 기반 실행 제어
4. **ChangeSet 관리**: ID와 Author 관리 규칙
5. **ddl-auto 설정**: `validate` 필수
6. **롤백 전략**: 항상 롤백을 정의
7. **배포 전 검증**: 체크리스트와 검증 방법
8. **성능 최적화**: 대량 데이터 처리 팁

**핵심 포인트:**
- `ddl-auto: validate`는 반드시 설정해야 합니다
- 가능한 모든 ChangeSet에 롤백을 정의합니다
- Precondition, Context, Label을 적절히 활용합니다
- ChangeSet ID는 일관된 규칙으로 관리합니다
- 운영 환경 배포 전에는 반드시 검증합니다

이제 Liquibase를 효과적으로 사용할 수 있는 모든 지식을 갖추었습니다. 실전에서 이 가이드를 참고하여 안전하고 효율적으로 데이터베이스 마이그레이션을 관리하세요!
