# Liquibase 튜토리얼 - INDEX 관리 시뮬레이션

## 1. 인덱스란?

**인덱스(Index)**는 데이터베이스에서 데이터를 빠르게 찾기 위한 자료구조입니다. 책의 목차와 비슷한 개념입니다.

### 1.1 인덱스가 필요한 이유

인덱스가 없으면:
- 테이블 전체를 스캔해야 합니다 (Full Table Scan)
- 데이터가 많을수록 느려집니다

인덱스가 있으면:
- 인덱스를 먼저 확인하여 빠르게 위치를 찾습니다
- 검색 속도가 크게 향상됩니다

### 1.2 인덱스 사용 시나리오

인덱스를 추가하는 경우:
- WHERE 절에서 자주 사용하는 컬럼
- JOIN에 사용하는 컬럼
- ORDER BY에 사용하는 컬럼
- UNIQUE 제약조건이 있는 컬럼 (자동으로 인덱스 생성됨)

## 2. 인덱스 추가

### 2.1 단일 컬럼 인덱스

가장 기본적인 인덱스입니다. 하나의 컬럼에 대한 인덱스를 생성합니다.

**시나리오:** `users` 테이블의 `username` 컬럼에 인덱스 추가

**파일:** `src/main/resources/db/changelog/v1/010-add-username-index.yaml`

```yaml
databaseChangeLog:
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
```

**설명:**
- `createIndex`: 인덱스를 생성하는 change type
- `indexName`: 인덱스 이름 (명명 규칙: `idx_테이블명_컬럼명`)
- `tableName`: 인덱스를 추가할 테이블명
- `columns`: 인덱스에 포함할 컬럼들

### 2.2 인덱스 이름 규칙

일관된 명명 규칙을 사용하는 것이 좋습니다:

**권장 형식:**
- `idx_테이블명_컬럼명`: 단일 컬럼 인덱스
- `idx_테이블명_컬럼1_컬럼2`: 복합 인덱스
- `uk_테이블명_컬럼명`: UNIQUE 인덱스

**예시:**
- `idx_users_email`: users 테이블의 email 인덱스
- `idx_users_created_at`: users 테이블의 created_at 인덱스
- `idx_sessions_user_id_status`: sessions 테이블의 user_id와 status 복합 인덱스

### 2.3 UNIQUE 인덱스

중복을 허용하지 않는 인덱스입니다:

```yaml
databaseChangeLog:
  - changeSet:
      id: 011-add-unique-email-index
      author: developer
      changes:
        - createIndex:
            indexName: uk_users_email
            tableName: users
            unique: true
            columns:
              - column:
                  name: email
```

**설명:**
- `unique: true`: UNIQUE 인덱스로 생성
- UNIQUE 인덱스는 중복 값을 허용하지 않습니다
- PRIMARY KEY나 UNIQUE 제약조건이 있으면 자동으로 인덱스가 생성됩니다

### 2.4 테이블 생성 시 인덱스 추가

테이블을 생성할 때 인덱스를 함께 추가할 수 있습니다:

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
        - createIndex:
            indexName: idx_users_email
            tableName: users
            columns:
              - column:
                  name: email
```

## 3. 복합 인덱스

여러 컬럼을 조합한 인덱스입니다. 복합 인덱스는 컬럼 순서가 중요합니다.

### 3.1 시나리오: user_id와 status 복합 인덱스

`sessions` 테이블에서 특정 사용자의 특정 상태 세션을 자주 조회하는 경우:

**파일:** `src/main/resources/db/changelog/v1/012-add-session-composite-index.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 012-add-session-composite-index
      author: developer
      changes:
        - createIndex:
            indexName: idx_sessions_user_id_status
            tableName: sessions
            columns:
              - column:
                  name: user_id
              - column:
                  name: status
```

**설명:**
- 여러 컬럼을 순서대로 나열합니다
- 첫 번째 컬럼(`user_id`)만 사용하는 쿼리에서도 인덱스가 활용됩니다
- 두 번째 컬럼(`status`)만 사용하는 쿼리에서는 인덱스가 활용되지 않을 수 있습니다

### 3.2 복합 인덱스 컬럼 순서

**올바른 순서:**
```yaml
# user_id를 먼저, status를 나중에
- createIndex:
    indexName: idx_sessions_user_id_status
    columns:
      - column:
          name: user_id      # 자주 사용, 선택도가 높음
      - column:
          name: status       # 덜 자주 사용
```

**이유:**
- `WHERE user_id = ? AND status = ?` → 인덱스 활용 ✅
- `WHERE user_id = ?` → 인덱스 활용 ✅
- `WHERE status = ?` → 인덱스 활용 ❌ (순서가 맞지 않음)

**선택도가 높은 컬럼을 앞에 배치**하는 것이 일반적인 규칙입니다.

## 4. 인덱스 삭제

### 4.1 시나리오: 불필요한 인덱스 삭제

더 이상 사용하지 않는 인덱스를 삭제하는 경우입니다.

**파일:** `src/main/resources/db/changelog/v1/013-drop-username-index.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 013-drop-username-index
      author: developer
      changes:
        - dropIndex:
            indexName: idx_users_username
            tableName: users
```

**설명:**
- `dropIndex`: 인덱스를 삭제하는 change type
- `indexName`: 삭제할 인덱스 이름
- `tableName`: 인덱스가 속한 테이블명

### 4.2 주의사항

인덱스를 삭제하면:
- 해당 인덱스를 사용하던 쿼리가 느려질 수 있습니다
- 삭제 전에 인덱스 사용 여부를 확인하는 것이 좋습니다

**확인 방법 (MySQL):**
```sql
-- 인덱스 사용 통계 확인
SHOW INDEX FROM users;

-- 쿼리 실행 계획 확인
EXPLAIN SELECT * FROM users WHERE username = 'test';
```

## 5. 실전 예시

### 5.1 시나리오: 세션 테이블 인덱스 최적화

`sessions` 테이블에 다음과 같은 인덱스를 추가합니다:
1. `user_id` 단일 인덱스 (사용자별 세션 조회)
2. `created_at` 단일 인덱스 (날짜별 조회)
3. `user_id`와 `status` 복합 인덱스 (사용자의 특정 상태 세션 조회)

**파일:** `src/main/resources/db/changelog/v1/014-optimize-session-indexes.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 014-optimize-session-indexes
      author: developer
      changes:
        - createIndex:
            indexName: idx_sessions_user_id
            tableName: sessions
            columns:
              - column:
                  name: user_id
        - createIndex:
            indexName: idx_sessions_created_at
            tableName: sessions
            columns:
              - column:
                  name: created_at
        - createIndex:
            indexName: idx_sessions_user_id_status
            tableName: sessions
            columns:
              - column:
                  name: user_id
              - column:
                  name: status
```

**설명:**
- 여러 인덱스를 한 ChangeSet에 추가할 수 있습니다
- 각 인덱스는 독립적으로 생성됩니다

### 5.2 인덱스 중복 고려

위 예시에서 `idx_sessions_user_id`와 `idx_sessions_user_id_status`가 중복될 수 있습니다.

**분석:**
- `idx_sessions_user_id_status`는 `user_id`만 사용하는 쿼리에서도 활용 가능
- 따라서 `idx_sessions_user_id`는 불필요할 수 있습니다

**최적화된 버전:**
```yaml
databaseChangeLog:
  - changeSet:
      id: 014-optimize-session-indexes
      author: developer
      changes:
        - createIndex:
            indexName: idx_sessions_created_at
            tableName: sessions
            columns:
              - column:
                  name: created_at
        - createIndex:
            indexName: idx_sessions_user_id_status
            tableName: sessions
            columns:
              - column:
                  name: user_id
              - column:
                  name: status
```

**이유:**
- `idx_sessions_user_id_status`가 `user_id` 단독 쿼리에서도 활용됨
- 중복 인덱스는 저장 공간과 업데이트 비용만 증가시킴

## 6. 실행 및 확인

### 6.1 실행

```bash
./gradlew bootRun
```

### 6.2 확인

**인덱스 목록 확인:**
```sql
SHOW INDEX FROM users;
```

**예상 결과:**
```
+-------+------------------+------------------+-------------+
| Table | Key_name        | Column_name      | Seq_in_index|
+-------+------------------+------------------+-------------+
| users | PRIMARY         | id               |           1 |
| users | idx_users_email | email            |           1 |
| users | idx_users_username | username     |           1 |
+-------+------------------+------------------+-------------+
```

**복합 인덱스 확인:**
```sql
SHOW INDEX FROM sessions WHERE Key_name = 'idx_sessions_user_id_status';
```

**예상 결과:**
```
+----------+------------------------------+-------------+-------------+
| Table    | Key_name                     | Column_name | Seq_in_index|
+----------+------------------------------+-------------+-------------+
| sessions | idx_sessions_user_id_status   | user_id     |           1 |
| sessions | idx_sessions_user_id_status   | status      |           2 |
+----------+------------------------------+-------------+-------------+
```

### 6.3 인덱스 사용 확인

**쿼리 실행 계획 확인:**
```sql
EXPLAIN SELECT * FROM users WHERE username = 'test';
```

**예상 결과:**
```
+----+-------------+-------+------+------------------+------------------+
| id | select_type | table | type | possible_keys    | key              |
+----+-------------+-------+------+------------------+------------------+
|  1 | SIMPLE      | users | ref  | idx_users_username| idx_users_username|
+----+-------------+-------+------+------------------+------------------+
```

`key` 컬럼에 인덱스 이름이 표시되면 인덱스가 사용된 것입니다.

## 7. 주의사항 및 베스트 프랙티스

### 7.1 인덱스는 적절히 사용

**너무 많은 인덱스:**
- INSERT, UPDATE, DELETE 성능 저하
- 저장 공간 증가

**너무 적은 인덱스:**
- SELECT 쿼리 성능 저하

**균형이 중요합니다.**

### 7.2 인덱스 선택 기준

인덱스를 추가하기 전에 고려사항:
1. 해당 컬럼이 WHERE 절에서 자주 사용되는가?
2. 해당 컬럼이 JOIN에 사용되는가?
3. 해당 컬럼이 ORDER BY에 사용되는가?
4. 쿼리 성능이 실제로 문제인가?

### 7.3 인덱스 이름 중복

같은 이름의 인덱스가 이미 존재하면 에러가 발생합니다:

**오류:**
```
liquibase.exception.DatabaseException: Duplicate key name 'idx_users_username'
```

**해결:**
- Precondition을 사용하여 인덱스가 없을 때만 생성:
  ```yaml
  - changeSet:
      id: 010-add-username-index
      author: developer
      preConditions:
        - onFail: MARK_RAN
        - not:
            - indexExists:
                tableName: users
                indexName: idx_users_username
      changes:
        - createIndex:
            # ...
  ```

## 8. 정리

이번 장에서는 인덱스를 관리하는 방법을 배웠습니다:

1. **인덱스 추가**: `createIndex` change type 사용
   - 단일 컬럼 인덱스
   - 복합 인덱스 (컬럼 순서 중요)
   - UNIQUE 인덱스

2. **인덱스 삭제**: `dropIndex` change type 사용
   - 삭제 전 사용 여부 확인 권장

3. **명명 규칙**: 일관된 이름 규칙 사용
   - `idx_테이블명_컬럼명`
   - `uk_테이블명_컬럼명` (UNIQUE)

**핵심 포인트:**
- 인덱스는 적절히 사용해야 합니다 (너무 많거나 적으면 안 됨)
- 복합 인덱스는 컬럼 순서가 중요합니다
- 인덱스 사용 여부는 EXPLAIN으로 확인할 수 있습니다

다음 장에서는 데이터 마이그레이션을 다루겠습니다.
