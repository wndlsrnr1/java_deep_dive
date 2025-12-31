# Liquibase 튜토리얼 - CREATE 시뮬레이션 (테이블 생성)

## 1. 시나리오: users 테이블 생성

실제 프로젝트에서 사용하는 `users` 테이블을 생성하는 ChangeSet을 작성해보겠습니다.

### 1.1 엔티티 분석

먼저 JPA 엔티티를 분석하여 어떤 테이블 구조가 필요한지 파악합니다:

```java
@Entity
@Table(name = "users", indexes = {
    @Index(name = "idx_users_email", columnList = "email")
})
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, unique = true, length = 255)
    private String email;
    
    @Column(nullable = false, length = 150)
    private String username;
    
    @Column(nullable = false, length = 128)
    private String password;
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private UserType type = UserType.USER;
    
    @Column(nullable = false)
    private Boolean isActive = true;
    
    @CreatedDate
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    @Column(nullable = false)
    private LocalDateTime updatedAt;
}
```

### 1.2 필요한 테이블 구조

엔티티를 분석한 결과:
- 테이블명: `users`
- 컬럼: `id`, `email`, `username`, `password`, `type`, `is_active`, `created_at`, `updated_at`
- 제약조건: `id`는 PRIMARY KEY, `email`은 UNIQUE
- 인덱스: `email` 컬럼에 인덱스 (`idx_users_email`)
- 자동 증가: `id`는 AUTO_INCREMENT

## 2. ChangeSet 작성

### 2.1 기본 구조

파일을 생성합니다: `src/main/resources/db/changelog/v1/001-create-users-table.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 001-create-users-table
      author: developer
      changes:
        - createTable:
            tableName: users
            columns:
              - column:
                  name: id
                  type: BIGINT
                  autoIncrement: true
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: email
                  type: VARCHAR(255)
                  constraints:
                    nullable: false
                    unique: true
              - column:
                  name: username
                  type: VARCHAR(150)
                  constraints:
                    nullable: false
              - column:
                  name: password
                  type: VARCHAR(128)
                  constraints:
                    nullable: false
              - column:
                  name: type
                  type: VARCHAR(20)
                  constraints:
                    nullable: false
                  defaultValue: USER
              - column:
                  name: is_active
                  type: BOOLEAN
                  constraints:
                    nullable: false
                  defaultValueBoolean: true
              - column:
                  name: created_at
                  type: DATETIME
                  constraints:
                    nullable: false
              - column:
                  name: updated_at
                  type: DATETIME
                  constraints:
                    nullable: false
```

### 2.2 인덱스 추가

이제 `email` 컬럼에 인덱스를 추가합니다. 같은 ChangeSet에 포함할 수 있습니다:

```yaml
databaseChangeLog:
  - changeSet:
      id: 001-create-users-table
      author: developer
      changes:
        - createTable:
            tableName: users
            columns:
              # ... 위의 컬럼 정의들 ...
        - createIndex:
            indexName: idx_users_email
            tableName: users
            columns:
              - column:
                  name: email
```

### 2.3 완전한 ChangeSet

전체 코드:

```yaml
databaseChangeLog:
  - changeSet:
      id: 001-create-users-table
      author: developer
      changes:
        - createTable:
            tableName: users
            columns:
              - column:
                  name: id
                  type: BIGINT
                  autoIncrement: true
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: email
                  type: VARCHAR(255)
                  constraints:
                    nullable: false
                    unique: true
              - column:
                  name: username
                  type: VARCHAR(150)
                  constraints:
                    nullable: false
              - column:
                  name: password
                  type: VARCHAR(128)
                  constraints:
                    nullable: false
              - column:
                  name: type
                  type: VARCHAR(20)
                  constraints:
                    nullable: false
                  defaultValue: USER
              - column:
                  name: is_active
                  type: BOOLEAN
                  constraints:
                    nullable: false
                  defaultValueBoolean: true
              - column:
                  name: created_at
                  type: DATETIME
                  constraints:
                    nullable: false
              - column:
                  name: updated_at
                  type: DATETIME
                  constraints:
                    nullable: false
        - createIndex:
            indexName: idx_users_email
            tableName: users
            columns:
              - column:
                  name: email
```

## 3. 마스터 파일에 추가

마스터 changelog 파일에 새 파일을 추가합니다:

**파일:** `src/main/resources/db/changelog/db.changelog-master.yaml`

```yaml
databaseChangeLog:
  - include:
      file: db/changelog/v1/001-create-users-table.yaml
```

## 4. 실행 방법

### 4.1 앱 실행 (자동 적용)

가장 간단한 방법은 애플리케이션을 실행하는 것입니다:

```bash
./gradlew bootRun
```

Liquibase가 자동으로 실행되어 테이블을 생성합니다.

### 4.2 로그 확인

정상적으로 실행되면 다음과 같은 로그를 볼 수 있습니다:

```
Liquibase: Reading changelog file: db/changelog/db.changelog-master.yaml
Liquibase: Successfully acquired change log lock
Liquibase: Creating database history table with name: DATABASECHANGELOG
Liquibase: Reading from database history table: DATABASECHANGELOG
Liquibase: ChangeSet db/changelog/v1/001-create-users-table.yaml::001-create-users-table::developer ran successfully
Liquibase: Successfully released change log lock
```

### 4.3 Gradle 플러그인 사용 (선택사항)

Gradle 플러그인을 설정했다면:

```bash
# 마이그레이션 상태 확인
./gradlew liquibaseStatus

# 마이그레이션 실행
./gradlew liquibaseUpdate
```

## 5. 확인 방법

### 5.1 데이터베이스 직접 확인

MySQL에 접속하여 테이블이 생성되었는지 확인:

```sql
-- 테이블 목록 확인
SHOW TABLES;

-- users 테이블 구조 확인
DESCRIBE users;

-- 인덱스 확인
SHOW INDEX FROM users;
```

### 5.2 예상 결과

**테이블 구조:**
```
+------------+--------------+------+-----+---------+----------------+
| Field      | Type         | Null | Key | Default | Extra          |
+------------+--------------+------+-----+---------+----------------+
| id         | bigint       | NO   | PRI | NULL    | auto_increment |
| email      | varchar(255) | NO   | UNI | NULL    |                |
| username   | varchar(150) | NO   |     | NULL    |                |
| password   | varchar(128) | NO   |     | NULL    |                |
| type       | varchar(20)  | NO   |     | USER    |                |
| is_active  | tinyint(1)   | NO   |     | 1       |                |
| created_at | datetime     | NO   |     | NULL    |                |
| updated_at | datetime     | NO   |     | NULL    |                |
+------------+--------------+------+-----+---------+----------------+
```

**인덱스:**
```
+------------------+------------+------------------+--------------+
| Table            | Key_name   | Column_name      | Seq_in_index|
+------------------+------------+------------------+--------------+
| users            | PRIMARY    | id               |            1|
| users            | idx_users_email | email      |            1|
+------------------+------------+------------------+--------------+
```

### 5.3 ChangeSet 이력 확인

Liquibase가 ChangeSet을 적용했는지 확인:

```sql
SELECT * FROM DATABASECHANGELOG 
WHERE ID = '001-create-users-table';
```

## 6. 여러 테이블 생성 예시

### 6.1 companies 테이블 생성

두 번째 테이블을 생성하는 예시입니다:

**파일:** `src/main/resources/db/changelog/v1/002-create-companies-table.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 002-create-companies-table
      author: developer
      changes:
        - createTable:
            tableName: companies
            columns:
              - column:
                  name: id
                  type: BIGINT
                  autoIncrement: true
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: name
                  type: VARCHAR(255)
                  constraints:
                    nullable: false
              - column:
                  name: created_at
                  type: DATETIME
                  constraints:
                    nullable: false
              - column:
                  name: updated_at
                  type: DATETIME
                  constraints:
                    nullable: false
```

### 6.2 마스터 파일 업데이트

마스터 파일에 두 번째 파일을 추가:

```yaml
databaseChangeLog:
  - include:
      file: db/changelog/v1/001-create-users-table.yaml
  - include:
      file: db/changelog/v1/002-create-companies-table.yaml
```

## 7. 주의사항

### 7.1 ChangeSet ID 중복

같은 파일 내에서 ChangeSet ID는 고유해야 합니다:

**잘못된 예:**
```yaml
databaseChangeLog:
  - changeSet:
      id: 001-create-users-table
      # ...
  - changeSet:
      id: 001-create-users-table  # ❌ 중복!
      # ...
```

**올바른 예:**
```yaml
databaseChangeLog:
  - changeSet:
      id: 001-create-users-table
      # ...
  - changeSet:
      id: 002-create-companies-table  # ✅ 고유한 ID
      # ...
```

### 7.2 테이블이 이미 존재하는 경우

테이블이 이미 존재하면 ChangeSet 실행이 실패합니다. 이 경우:

1. **Precondition 사용**: 테이블이 없을 때만 생성
2. **기존 테이블 삭제**: 개발 환경에서만 (주의!)
3. **generate-changelog 사용**: 기존 DB에서 changelog 생성 (나중에 다룸)

### 7.3 데이터 타입 매핑

MySQL과 Liquibase의 데이터 타입 매핑:

| Liquibase | MySQL | 설명 |
|-----------|-------|------|
| `BIGINT` | `BIGINT` | 64비트 정수 |
| `VARCHAR(n)` | `VARCHAR(n)` | 가변 길이 문자열 |
| `BOOLEAN` | `TINYINT(1)` | 불린 값 |
| `DATETIME` | `DATETIME` | 날짜와 시간 |
| `TEXT` | `TEXT` | 긴 텍스트 |

## 8. 정리

이번 장에서는 테이블을 생성하는 ChangeSet을 작성하는 방법을 배웠습니다:

1. **엔티티 분석**: JPA 엔티티를 분석하여 필요한 테이블 구조 파악
2. **ChangeSet 작성**: `createTable` change type 사용
3. **인덱스 추가**: `createIndex` change type 사용
4. **마스터 파일 업데이트**: 새 changelog 파일을 마스터에 추가
5. **실행 및 확인**: 앱 실행 후 데이터베이스 확인

**핵심 포인트:**
- ChangeSet ID는 고유해야 합니다
- 컬럼 제약조건(`nullable`, `unique`, `primaryKey`)을 명확히 지정합니다
- 기본값(`defaultValue`)을 설정할 수 있습니다
- 인덱스는 별도의 change로 추가할 수 있습니다

다음 장에서는 기존 테이블을 수정하는 방법을 배우겠습니다.
