# Liquibase 튜토리얼 - 데이터 마이그레이션 시뮬레이션

## 1. 데이터 마이그레이션이란?

**데이터 마이그레이션**은 스키마 변경뿐만 아니라 **데이터 자체를 변경**하는 작업입니다. 예를 들어:
- 초기 데이터(시드 데이터) 삽입
- 기존 데이터 업데이트
- 데이터 변환 (예: 형식 변경)
- 데이터 정리 (예: NULL 값 처리)

Liquibase는 스키마 변경뿐만 아니라 데이터 변경도 ChangeSet으로 관리할 수 있습니다.

## 2. CSV로 시드 데이터 삽입

### 2.1 시나리오: 초기 회사 데이터 삽입

시스템에 기본 회사 데이터를 CSV 파일로 삽입하는 경우입니다.

### 2.2 CSV 파일 작성

**파일:** `src/main/resources/db/changelog/data/companies.csv`

```csv
name
"Acme Corporation"
"Tech Solutions Inc"
"Global Industries Ltd"
```

**설명:**
- 첫 번째 줄은 컬럼명 (헤더)
- 이후 줄은 데이터
- 문자열은 따옴표로 감쌀 수 있습니다

### 2.3 ChangeSet 작성

**파일:** `src/main/resources/db/changelog/v1/015-insert-initial-companies.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 015-insert-initial-companies
      author: developer
      changes:
        - loadData:
            file: db/changelog/data/companies.csv
            tableName: companies
            separator: ","
            encoding: UTF-8
```

**설명:**
- `loadData`: CSV 파일에서 데이터를 로드하는 change type
- `file`: CSV 파일 경로 (classpath 기준)
- `tableName`: 데이터를 삽입할 테이블명
- `separator`: 구분자 (기본값: 쉼표)
- `encoding`: 파일 인코딩 (기본값: UTF-8)

### 2.4 자동 생성 컬럼 처리

`id`, `created_at`, `updated_at` 같은 자동 생성 컬럼은 CSV에 포함하지 않습니다:

**CSV 파일:**
```csv
name
"Acme Corporation"
```

**테이블 구조:**
```sql
CREATE TABLE companies (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL
);
```

Liquibase는 CSV에 없는 컬럼을 자동으로 처리합니다:
- `id`: AUTO_INCREMENT로 자동 생성
- `created_at`, `updated_at`: JPA Auditing으로 자동 생성 (또는 기본값)

### 2.5 컬럼 매핑

CSV 컬럼명과 테이블 컬럼명이 다를 때:

**CSV 파일:**
```csv
company_name
"Acme Corporation"
```

**ChangeSet:**
```yaml
- loadData:
    file: db/changelog/data/companies.csv
    tableName: companies
    columns:
      - column:
          name: name
          header: company_name
```

**설명:**
- `header`: CSV 파일의 컬럼명
- `name`: 테이블의 컬럼명

## 3. 단건 데이터 삽입

### 3.1 시나리오: 기본 관리자 계정 생성

시스템에 기본 관리자 계정을 생성하는 경우입니다.

### 3.2 ChangeSet 작성

**파일:** `src/main/resources/db/changelog/v1/016-insert-admin-user.yaml`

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
              - column:
                  name: username
                  value: Administrator
              - column:
                  name: password
                  value: $2a$10$encrypted_password_hash_here
              - column:
                  name: type
                  value: ADMIN
              - column:
                  name: is_active
                  valueBoolean: true
```

**설명:**
- `insert`: 단건 데이터를 삽입하는 change type
- `tableName`: 데이터를 삽입할 테이블명
- `columns`: 삽입할 컬럼들의 리스트
- `value`: 문자열 값
- `valueBoolean`: 불린 값
- `valueNumeric`: 숫자 값
- `valueDate`: 날짜 값

### 3.3 여러 레코드 삽입

여러 레코드를 한 ChangeSet에 삽입:

```yaml
databaseChangeLog:
  - changeSet:
      id: 017-insert-multiple-users
      author: developer
      changes:
        - insert:
            tableName: users
            columns:
              - column:
                  name: email
                  value: user1@example.com
              - column:
                  name: username
                  value: User One
              # ... 다른 컬럼들 ...
        - insert:
            tableName: users
            columns:
              - column:
                  name: email
                  value: user2@example.com
              - column:
                  name: username
                  value: User Two
              # ... 다른 컬럼들 ...
```

## 4. 데이터 업데이트

### 4.1 시나리오: 기존 데이터 수정

기존 사용자의 데이터를 업데이트하는 경우입니다.

### 4.2 ChangeSet 작성

**파일:** `src/main/resources/db/changelog/v1/018-update-user-data.yaml`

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
```

**설명:**
- `update`: 데이터를 업데이트하는 change type
- `tableName`: 업데이트할 테이블명
- `columns`: 업데이트할 컬럼들
- `where`: 업데이트 조건 (SQL WHERE 절)

### 4.3 여러 컬럼 동시 업데이트

```yaml
- update:
    tableName: users
    columns:
      - column:
          name: username
          value: New Username
      - column:
          name: is_active
          valueBoolean: false
    where: email = 'user@example.com'
```

### 4.4 여러 레코드 업데이트

조건에 맞는 모든 레코드를 업데이트:

```yaml
- update:
    tableName: users
    columns:
      - column:
          name: type
          value: USER
    where: type IS NULL
```

**주의사항:**
- `where` 절이 없으면 **모든 레코드**가 업데이트됩니다
- 항상 `where` 절을 명시하는 것이 안전합니다

## 5. 조건부 데이터 삽입

### 5.1 시나리오: 데이터가 없을 때만 삽입

이미 데이터가 있으면 삽입하지 않고, 없을 때만 삽입하는 경우입니다.

### 5.2 Precondition 사용

**파일:** `src/main/resources/db/changelog/v1/019-conditional-insert.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 019-conditional-insert
      author: developer
      preConditions:
        - onFail: MARK_RAN
        - sqlCheck:
            expectedResult: 0
            sql: SELECT COUNT(*) FROM users WHERE email = 'admin@example.com'
      changes:
        - insert:
            tableName: users
            columns:
              - column:
                  name: email
                  value: admin@example.com
              - column:
                  name: username
                  value: Administrator
              # ... 다른 컬럼들 ...
```

**설명:**
- `preConditions`: ChangeSet 실행 전 조건 확인
- `onFail: MARK_RAN`: 조건이 맞지 않으면 실행하지 않고 "실행됨"으로 표시
- `sqlCheck`: SQL 쿼리 결과로 조건 확인
- `expectedResult: 0`: 결과가 0이어야 함 (데이터가 없어야 함)

### 5.3 다른 Precondition 예시

**테이블이 존재할 때만 실행:**
```yaml
preConditions:
  - onFail: MARK_RAN
  - tableExists:
      tableName: users
```

**컬럼이 존재할 때만 실행:**
```yaml
preConditions:
  - onFail: MARK_RAN
  - columnExists:
      tableName: users
      columnName: phone_number
```

## 6. 대량 데이터 마이그레이션 전략

### 6.1 문제점

대량의 데이터를 마이그레이션할 때:
- 한 번에 처리하면 시간이 오래 걸립니다
- 트랜잭션이 길어져 락이 발생할 수 있습니다
- 메모리 부족이 발생할 수 있습니다

### 6.2 배치 처리

**방법 1: 여러 ChangeSet으로 분리**
```yaml
# 020-migrate-users-batch-1.yaml
- changeSet:
    id: 020-migrate-users-batch-1
    changes:
      - update:
          tableName: users
          columns:
            - column:
                name: type
                value: USER
          where: id BETWEEN 1 AND 1000

# 021-migrate-users-batch-2.yaml
- changeSet:
    id: 021-migrate-users-batch-2
    changes:
      - update:
          tableName: users
          columns:
            - column:
                name: type
                value: USER
          where: id BETWEEN 1001 AND 2000
```

**방법 2: 커스텀 SQL 사용**
```yaml
- changeSet:
    id: 022-bulk-update-users
    author: developer
    changes:
      - sql:
          sql: |
            UPDATE users 
            SET type = 'USER' 
            WHERE type IS NULL
            LIMIT 1000
```

### 6.3 점진적 마이그레이션

1. **1단계**: 새 컬럼 추가 (NULL 허용)
2. **2단계**: 기존 데이터를 새 형식으로 변환 (배치 처리)
3. **3단계**: 새 컬럼을 NOT NULL로 변경
4. **4단계**: 기존 컬럼 삭제

이렇게 단계적으로 진행하면 안전하게 마이그레이션할 수 있습니다.

## 7. 실행 및 확인

### 7.1 실행

```bash
./gradlew bootRun
```

### 7.2 확인

**데이터 확인:**
```sql
-- 삽입된 데이터 확인
SELECT * FROM companies;

-- 업데이트된 데이터 확인
SELECT * FROM users WHERE email = 'admin@example.com';
```

**ChangeSet 이력 확인:**
```sql
SELECT * FROM DATABASECHANGELOG 
WHERE ID LIKE '01%' 
ORDER BY DATEEXECUTED;
```

## 8. 주의사항

### 8.1 데이터 중복

같은 ChangeSet을 여러 번 실행하면 데이터가 중복될 수 있습니다:

**문제:**
```yaml
- insert:
    tableName: users
    columns:
      - column:
          name: email
          value: admin@example.com
```

**해결: Precondition 사용**
```yaml
preConditions:
  - onFail: MARK_RAN
  - sqlCheck:
      expectedResult: 0
      sql: SELECT COUNT(*) FROM users WHERE email = 'admin@example.com'
```

### 8.2 외래 키 제약조건

관련 테이블이 있는 경우 순서를 고려해야 합니다:

**올바른 순서:**
1. 부모 테이블 데이터 삽입 (예: companies)
2. 자식 테이블 데이터 삽입 (예: users)

### 8.3 암호화된 데이터

비밀번호 같은 민감한 데이터는 암호화된 상태로 저장해야 합니다:

```yaml
- insert:
    tableName: users
    columns:
      - column:
          name: password
          value: $2a$10$encrypted_hash_here  # BCrypt 해시
```

**주의:** 평문 비밀번호를 직접 저장하지 마세요!

## 9. 정리

이번 장에서는 데이터 마이그레이션을 다루는 방법을 배웠습니다:

1. **CSV로 시드 데이터 삽입**: `loadData` change type 사용
2. **단건 데이터 삽입**: `insert` change type 사용
3. **데이터 업데이트**: `update` change type 사용
4. **조건부 실행**: `preConditions` 사용하여 중복 방지

**핵심 포인트:**
- 데이터 마이그레이션도 ChangeSet으로 관리할 수 있습니다
- 중복 방지를 위해 Precondition을 사용하는 것이 좋습니다
- 대량 데이터는 배치 처리로 나누어 처리합니다
- 외래 키 제약조건을 고려하여 순서를 정합니다

다음 장에서는 롤백을 다루겠습니다.
