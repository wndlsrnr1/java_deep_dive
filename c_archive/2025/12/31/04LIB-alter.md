# Liquibase 튜토리얼 - ALTER 시뮬레이션 (컬럼 추가/수정/삭제)

## 1. 컬럼 추가

### 1.1 시나리오: users 테이블에 phone_number 컬럼 추가

기존 `users` 테이블에 전화번호를 저장할 컬럼을 추가하는 상황입니다.

### 1.2 ChangeSet 작성

**파일:** `src/main/resources/db/changelog/v1/003-add-phone-number-to-users.yaml`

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
```

**설명:**
- `addColumn`: 컬럼을 추가하는 change type
- `tableName`: 컬럼을 추가할 테이블명
- `columns`: 추가할 컬럼들의 리스트
- `nullable: true`: NULL 값을 허용 (기존 데이터가 있으므로)

### 1.3 NOT NULL 컬럼 추가하기

만약 NOT NULL 컬럼을 추가해야 한다면, 기본값을 반드시 지정해야 합니다:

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
                    nullable: false
                  defaultValue: ""  # 기본값 필수!
```

**왜 기본값이 필요한가요?**
- 기존 레코드가 있는 경우, 새 컬럼에 값이 없으면 NULL이 됩니다
- NOT NULL 제약조건이 있으면 에러가 발생합니다
- 따라서 기본값을 지정해야 합니다

### 1.4 마스터 파일 업데이트

마스터 파일에 추가:

```yaml
databaseChangeLog:
  - include:
      file: db/changelog/v1/001-create-users-table.yaml
  - include:
      file: db/changelog/v1/002-create-companies-table.yaml
  - include:
      file: db/changelog/v1/003-add-phone-number-to-users.yaml
```

### 1.5 실행 및 확인

앱을 실행하면 자동으로 컬럼이 추가됩니다:

```bash
./gradlew bootRun
```

**확인:**
```sql
DESCRIBE users;
```

**예상 결과:**
```
+--------------+-------------+------+-----+---------+-------+
| Field        | Type        | Null | Key | Default | Extra |
+--------------+-------------+------+-----+---------+-------+
| ...          | ...          | ...  | ... | ...     | ...   |
| phone_number | varchar(20)  | YES  |     | NULL    |       |
+--------------+-------------+------+-----+---------+-------+
```

## 2. 컬럼 수정

### 2.1 시나리오: email 컬럼 길이 변경

`email` 컬럼의 최대 길이를 255에서 320으로 변경하는 상황입니다 (더 긴 이메일 주소 지원).

### 2.2 ChangeSet 작성

**파일:** `src/main/resources/db/changelog/v1/004-modify-email-length.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 004-modify-email-length
      author: developer
      changes:
        - modifyDataType:
            tableName: users
            columnName: email
            newDataType: VARCHAR(320)
```

**설명:**
- `modifyDataType`: 컬럼의 데이터 타입을 변경하는 change type
- `tableName`: 수정할 테이블명
- `columnName`: 수정할 컬럼명
- `newDataType`: 새로운 데이터 타입

### 2.3 주의사항: 데이터 손실 가능성

**길이를 줄이는 경우:**
```yaml
# 255 → 100으로 줄이는 경우
- modifyDataType:
    tableName: users
    columnName: email
    newDataType: VARCHAR(100)  # ⚠️ 위험!
```

**문제점:**
- 기존 데이터 중 100자를 초과하는 값이 있으면 에러가 발생합니다
- 데이터 손실이 발생할 수 있습니다

**안전한 방법:**
1. 먼저 데이터를 확인합니다:
   ```sql
   SELECT email, LENGTH(email) as len 
   FROM users 
   WHERE LENGTH(email) > 100;
   ```

2. 데이터를 정리한 후 변경합니다:
   ```sql
   UPDATE users 
   SET email = LEFT(email, 100) 
   WHERE LENGTH(email) > 100;
   ```

3. 그 다음 ChangeSet을 실행합니다

### 2.4 컬럼명 변경

컬럼명을 변경하는 경우:

```yaml
databaseChangeLog:
  - changeSet:
      id: 005-rename-username-column
      author: developer
      changes:
        - renameColumn:
            tableName: users
            oldColumnName: username
            newColumnName: display_name
            columnDataType: VARCHAR(150)
```

**주의사항:**
- `columnDataType`을 반드시 지정해야 합니다
- 기존 데이터는 그대로 유지됩니다

### 2.5 컬럼 제약조건 변경

컬럼을 NULL 허용에서 NOT NULL로 변경:

```yaml
databaseChangeLog:
  - changeSet:
      id: 006-make-phone-number-not-null
      author: developer
      changes:
        - addNotNullConstraint:
            tableName: users
            columnName: phone_number
            columnDataType: VARCHAR(20)
```

**주의사항:**
- 기존에 NULL 값이 있으면 에러가 발생합니다
- 먼저 NULL 값을 처리해야 합니다:
  ```sql
  UPDATE users SET phone_number = '' WHERE phone_number IS NULL;
  ```

## 3. 컬럼 삭제

### 3.1 시나리오: 불필요한 컬럼 삭제

더 이상 사용하지 않는 컬럼을 삭제하는 상황입니다.

### 3.2 ChangeSet 작성

**파일:** `src/main/resources/db/changelog/v1/007-drop-phone-number.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 007-drop-phone-number
      author: developer
      changes:
        - dropColumn:
            tableName: users
            columnName: phone_number
```

**설명:**
- `dropColumn`: 컬럼을 삭제하는 change type
- `tableName`: 컬럼을 삭제할 테이블명
- `columnName`: 삭제할 컬럼명

### 3.3 주의사항: 롤백 고려

컬럼을 삭제하면 **데이터가 영구적으로 삭제**됩니다. 롤백을 고려한다면:

**방법 1: 롤백 태그 추가**
```yaml
databaseChangeLog:
  - changeSet:
      id: 007-drop-phone-number
      author: developer
      rollback:
        - addColumn:
            tableName: users
            columns:
              - column:
                  name: phone_number
                  type: VARCHAR(20)
                  constraints:
                    nullable: true
      changes:
        - dropColumn:
            tableName: users
            columnName: phone_number
```

**방법 2: Soft Delete 패턴**
컬럼을 삭제하지 않고 사용하지 않는 것으로 표시:
```yaml
# 컬럼을 삭제하지 않고 deprecated로 표시
# 실제 삭제는 나중에 진행
```

### 3.4 여러 컬럼 동시 삭제

여러 컬럼을 한 번에 삭제:

```yaml
databaseChangeLog:
  - changeSet:
      id: 008-drop-multiple-columns
      author: developer
      changes:
        - dropColumn:
            tableName: users
            columnName: phone_number
        - dropColumn:
            tableName: users
            columnName: old_field
```

## 4. 실전 예시: 단계별 변경

### 4.1 시나리오

`users` 테이블에 프로필 정보를 추가하는 과정:
1. `profile_image_url` 컬럼 추가 (NULL 허용)
2. `bio` 컬럼 추가 (NULL 허용, TEXT 타입)
3. `birth_date` 컬럼 추가 (NULL 허용, DATE 타입)

### 4.2 ChangeSet 작성

**파일:** `src/main/resources/db/changelog/v1/009-add-profile-fields.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 009-add-profile-fields
      author: developer
      changes:
        - addColumn:
            tableName: users
            columns:
              - column:
                  name: profile_image_url
                  type: VARCHAR(500)
                  constraints:
                    nullable: true
              - column:
                  name: bio
                  type: TEXT
                  constraints:
                    nullable: true
              - column:
                  name: birth_date
                  type: DATE
                  constraints:
                    nullable: true
```

**설명:**
- 여러 컬럼을 한 ChangeSet에 추가할 수 있습니다
- 각 컬럼은 독립적으로 정의됩니다
- 순서는 중요하지 않습니다 (동시에 추가됨)

## 5. 실행 및 확인

### 5.1 실행

```bash
./gradlew bootRun
```

### 5.2 확인

```sql
-- 테이블 구조 확인
DESCRIBE users;

-- 특정 컬럼만 확인
SHOW COLUMNS FROM users LIKE 'phone_number';
```

### 5.3 ChangeSet 이력 확인

```sql
SELECT * FROM DATABASECHANGELOG 
WHERE ID LIKE '00%' 
ORDER BY DATEEXECUTED;
```

## 6. 자주 발생하는 오류와 해결

### 6.1 컬럼이 이미 존재하는 경우

**오류:**
```
liquibase.exception.DatabaseException: Duplicate column name 'phone_number'
```

**원인:**
- 컬럼이 이미 존재하는데 다시 추가하려고 함
- ChangeSet이 중복 실행됨

**해결:**
- Precondition을 사용하여 컬럼이 없을 때만 추가:
  ```yaml
  - changeSet:
      id: 003-add-phone-number-to-users
      author: developer
      preConditions:
        - onFail: MARK_RAN
        - not:
            - columnExists:
                tableName: users
                columnName: phone_number
      changes:
        - addColumn:
            # ...
  ```

### 6.2 NOT NULL 제약조건 위반

**오류:**
```
liquibase.exception.DatabaseException: Column 'phone_number' cannot be null
```

**원인:**
- NOT NULL 컬럼을 추가했는데 기본값이 없음
- 기존 레코드에 NULL 값이 들어감

**해결:**
- 기본값을 지정하거나 NULL 허용으로 변경

### 6.3 데이터 타입 변환 실패

**오류:**
```
liquibase.exception.DatabaseException: Data truncation: Data too long for column 'email'
```

**원인:**
- 컬럼 길이를 줄였는데 기존 데이터가 더 김

**해결:**
- 먼저 데이터를 정리한 후 변경

## 7. 정리

이번 장에서는 테이블을 수정하는 ChangeSet을 작성하는 방법을 배웠습니다:

1. **컬럼 추가**: `addColumn` change type 사용
   - NULL 허용 컬럼은 기본값 없이 추가 가능
   - NOT NULL 컬럼은 반드시 기본값 지정 필요

2. **컬럼 수정**: `modifyDataType`, `renameColumn` 등 사용
   - 데이터 손실 가능성을 항상 고려
   - 길이를 줄일 때는 사전에 데이터 확인

3. **컬럼 삭제**: `dropColumn` change type 사용
   - 데이터 영구 삭제 주의
   - 롤백을 고려하여 rollback 태그 추가 권장

**핵심 포인트:**
- 기존 데이터가 있는 경우 기본값이나 NULL 허용을 고려해야 합니다
- 데이터 손실 가능성을 항상 확인해야 합니다
- 롤백 가능한 변경을 작성하는 것이 좋습니다

다음 장에서는 인덱스를 관리하는 방법을 배우겠습니다.
