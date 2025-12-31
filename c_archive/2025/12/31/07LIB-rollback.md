# Liquibase 튜토리얼 - ROLLBACK 시뮬레이션

## 1. 롤백이란?

**롤백(Rollback)**은 이미 적용된 변경사항을 되돌리는 작업입니다. 마치 Git의 `git revert`와 비슷한 개념입니다.

### 1.1 롤백이 필요한 경우

- 변경사항에 문제가 발견된 경우
- 잘못된 마이그레이션이 적용된 경우
- 테스트 후 변경사항을 되돌려야 하는 경우

### 1.2 롤백의 종류

Liquibase는 여러 종류의 롤백을 지원합니다:

1. **ChangeSet별 롤백**: 각 ChangeSet에 롤백 방법을 정의
2. **Count 기반 롤백**: 최근 N개의 ChangeSet을 롤백
3. **Tag 기반 롤백**: 특정 태그까지 롤백
4. **Date 기반 롤백**: 특정 날짜까지 롤백

## 2. ChangeSet별 롤백 정의

### 2.1 기본 롤백 작성

각 ChangeSet에 `rollback` 태그를 추가하여 롤백 방법을 정의할 수 있습니다.

**예시: 컬럼 추가의 롤백**

```yaml
databaseChangeLog:
  - changeSet:
      id: 003-add-phone-number-to-users
      author: developer
      changes:
        - addColumn:
            tableName: users
            columns:
              - column:
                  name: phone_number
                  type: VARCHAR(20)
                  constraints:
                    nullable: true
      rollback:
        - dropColumn:
            tableName: users
            columnName: phone_number
```

**설명:**
- `rollback`: 롤백 방법을 정의하는 태그
- 컬럼을 추가한 경우, 롤백은 컬럼을 삭제하는 것입니다

### 2.2 테이블 생성의 롤백

```yaml
databaseChangeLog:
  - changeSet:
      id: 001-create-users-table
      author: developer
      changes:
        - createTable:
            tableName: users
            columns:
              # ... 컬럼 정의 ...
      rollback:
        - dropTable:
            tableName: users
```

**설명:**
- 테이블을 생성한 경우, 롤백은 테이블을 삭제하는 것입니다

### 2.3 데이터 삽입의 롤백

```yaml
databaseChangeLog:
  - changeSet:
      id: 016-insert-admin-user
      author: developer
      changes:
        - insert:
            tableName: users
            columns:
              - column:
                  name: email
                  value: admin@example.com
              # ... 다른 컬럼들 ...
      rollback:
        - delete:
            tableName: users
            where: email = 'admin@example.com'
```

**설명:**
- 데이터를 삽입한 경우, 롤백은 해당 데이터를 삭제하는 것입니다
- `where` 절로 삽입한 데이터를 정확히 식별합니다

### 2.4 데이터 업데이트의 롤백

데이터 업데이트의 롤백은 복잡할 수 있습니다. 원래 값을 저장해야 합니다:

```yaml
databaseChangeLog:
  - changeSet:
      id: 018-update-user-data
      author: developer
      changes:
        - update:
            tableName: users
            columns:
              - column:
                  name: type
                  value: ADMIN
            where: email = 'admin@example.com'
      rollback:
        - update:
            tableName: users
            columns:
              - column:
                  name: type
                  value: USER
            where: email = 'admin@example.com'
```

**주의사항:**
- 원래 값을 정확히 알아야 롤백할 수 있습니다
- 복잡한 업데이트는 롤백이 어려울 수 있습니다

## 3. 롤백 명령어 실행

### 3.1 Count 기반 롤백

최근 N개의 ChangeSet을 롤백합니다.

**Gradle 플러그인 사용:**
```bash
# 최근 1개 ChangeSet 롤백
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=1

# 최근 3개 ChangeSet 롤백
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=3
```

**Liquibase CLI 사용:**
```bash
liquibase rollback-count 1
```

### 3.2 Tag 기반 롤백

특정 태그까지 롤백합니다. 먼저 태그를 생성해야 합니다.

**태그 생성:**
```bash
# 현재 상태에 태그 생성
./gradlew liquibaseTag -PliquibaseCommandValue=v1.0.0
```

**태그까지 롤백:**
```bash
# v1.0.0 태그까지 롤백
./gradlew liquibaseRollback -PliquibaseCommandValue=v1.0.0
```

### 3.3 Date 기반 롤백

특정 날짜/시간까지 롤백합니다:

```bash
# 2024-01-01 00:00:00까지 롤백
liquibase rollback-to-date "2024-01-01 00:00:00"
```

## 4. 롤백 가능한 변경 작성 방법

### 4.1 항상 롤백을 정의하세요

가능한 모든 ChangeSet에 롤백을 정의하는 것이 좋습니다:

```yaml
- changeSet:
    id: 010-add-username-index
    author: developer
    changes:
      - createIndex:
          indexName: idx_users_username
          tableName: users
          columns:
            - column:
                name: username
    rollback:
      - dropIndex:
          indexName: idx_users_username
          tableName: users
```

### 4.2 롤백이 어려운 경우

일부 변경은 롤백이 어렵거나 불가능할 수 있습니다:

**롤백 불가능한 경우:**
- 데이터 삭제 (DELETE)
- 컬럼 삭제 후 데이터 손실
- 복잡한 데이터 변환

**대응 방법:**
```yaml
- changeSet:
    id: 007-drop-phone-number
    author: developer
    changes:
      - dropColumn:
          tableName: users
          columnName: phone_number
    rollback:
      - sql:
          sql: |
            -- ⚠️ 주의: 데이터는 복구할 수 없습니다
            -- 컬럼만 다시 생성합니다
            ALTER TABLE users ADD COLUMN phone_number VARCHAR(20) NULL
```

또는:

```yaml
rollback:
  - sql:
      sql: |
        -- 롤백 불가능: 데이터가 이미 삭제됨
        -- 컬럼만 다시 생성
        ALTER TABLE users ADD COLUMN phone_number VARCHAR(20) NULL
```

## 5. 롤백 불가능한 변경과 대응

### 5.1 데이터 삭제

데이터를 삭제한 경우, 롤백으로 복구할 수 없습니다:

```yaml
- changeSet:
    id: 023-delete-old-users
    author: developer
    changes:
      - delete:
          tableName: users
          where: created_at < '2020-01-01'
    rollback:
      - sql:
          sql: |
            -- ⚠️ 롤백 불가능: 삭제된 데이터는 복구할 수 없습니다
            -- 이 ChangeSet은 신중하게 실행해야 합니다
```

**대응:**
- 삭제 전에 백업을 생성합니다
- Soft Delete 패턴을 사용합니다 (삭제 플래그만 설정)

### 5.2 컬럼 삭제

컬럼을 삭제하면 데이터가 영구적으로 손실됩니다:

```yaml
- changeSet:
    id: 007-drop-phone-number
    author: developer
    changes:
      - dropColumn:
          tableName: users
          columnName: phone_number
    rollback:
      - sql:
          sql: |
            -- 컬럼만 다시 생성 (데이터는 복구 불가)
            ALTER TABLE users ADD COLUMN phone_number VARCHAR(20) NULL
```

**대응:**
- 삭제 전에 데이터를 백업합니다
- 단계적으로 진행합니다 (먼저 사용 중지 → 나중에 삭제)

### 5.3 복잡한 데이터 변환

복잡한 데이터 변환은 롤백이 어려울 수 있습니다:

```yaml
- changeSet:
    id: 024-transform-user-data
    author: developer
    changes:
      - sql:
          sql: |
            UPDATE users 
            SET email = LOWER(email),
                username = UPPER(username)
    rollback:
      - sql:
          sql: |
            -- ⚠️ 정확한 롤백 불가능
            -- 원래 값이 이미 변경됨
            -- 백업에서 복구해야 함
```

**대응:**
- 변환 전에 백업 테이블을 생성합니다
- 단계적으로 진행합니다

## 6. 롤백 전략

### 6.1 개발 환경

개발 환경에서는 자유롭게 롤백할 수 있습니다:

```bash
# 최근 변경사항 롤백
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=1

# 데이터베이스 초기화 후 다시 마이그레이션
./gradlew liquibaseDropAll
./gradlew liquibaseUpdate
```

### 6.2 운영 환경

운영 환경에서는 신중하게 롤백해야 합니다:

1. **백업 생성**: 롤백 전에 데이터베이스 백업
2. **테스트**: 스테이징 환경에서 먼저 테스트
3. **점검 시간**: 사용자가 적은 시간에 실행
4. **모니터링**: 롤백 후 시스템 상태 확인

### 6.3 롤백 vs 새 마이그레이션

문제가 발견되었을 때:

**롤백 사용:**
- 최근에 적용한 변경사항을 되돌려야 할 때
- 빠르게 원래 상태로 복구해야 할 때

**새 마이그레이션 사용:**
- 롤백이 복잡하거나 불가능할 때
- 다른 변경사항과 함께 수정해야 할 때
- 더 안전한 방법으로 수정할 때

## 7. 롤백 확인

### 7.1 롤백 상태 확인

롤백 후 ChangeSet 이력을 확인:

```sql
SELECT * FROM DATABASECHANGELOG 
ORDER BY DATEEXECUTED DESC;
```

**롤백된 ChangeSet:**
- `EXECTYPE`이 `ROLLBACK`으로 표시됩니다

### 7.2 데이터 확인

롤백 후 데이터 상태를 확인:

```sql
-- 테이블이 삭제되었는지 확인
SHOW TABLES LIKE 'users';

-- 컬럼이 삭제되었는지 확인
DESCRIBE users;

-- 데이터가 롤백되었는지 확인
SELECT * FROM users WHERE email = 'admin@example.com';
```

## 8. 실전 예시

### 8.1 시나리오: 잘못된 컬럼 추가 후 롤백

1. **잘못된 ChangeSet 적용:**
```yaml
- changeSet:
    id: 003-add-wrong-column
    author: developer
    changes:
      - addColumn:
          tableName: users
          columns:
            - column:
                name: wrong_field
                type: VARCHAR(100)
```

2. **롤백 실행:**
```bash
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=1
```

3. **올바른 ChangeSet 작성:**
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

4. **다시 적용:**
```bash
./gradlew bootRun
```

## 9. 정리

이번 장에서는 롤백을 다루는 방법을 배웠습니다:

1. **ChangeSet별 롤백**: 각 ChangeSet에 `rollback` 태그 정의
2. **롤백 명령어**: Count, Tag, Date 기반 롤백
3. **롤백 전략**: 개발/운영 환경별 전략
4. **롤백 불가능한 경우**: 대응 방법

**핵심 포인트:**
- 가능한 모든 ChangeSet에 롤백을 정의하는 것이 좋습니다
- 데이터 삭제나 복잡한 변환은 롤백이 어려울 수 있습니다
- 운영 환경에서는 신중하게 롤백해야 합니다
- 롤백이 복잡하면 새 마이그레이션을 작성하는 것이 나을 수 있습니다

다음 장에서는 실전 워크플로우와 자주 사용하는 명령어를 정리하겠습니다.
