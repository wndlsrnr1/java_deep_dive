# Liquibase 튜토리얼 - 실전 워크플로우 및 명령어 정리

## 1. 개발 중 일반적인 흐름

### 1.1 전체 워크플로우

일반적인 개발 흐름은 다음과 같습니다:

```
1. 엔티티 변경 (또는 요구사항 분석)
   ↓
2. Changelog 파일 작성
   ↓
3. 마스터 파일 업데이트
   ↓
4. 앱 실행 (자동 마이그레이션)
   ↓
5. 데이터베이스 확인
   ↓
6. 테스트
```

### 1.2 단계별 상세 설명

#### 1단계: 엔티티 변경

JPA 엔티티를 수정하거나 새로운 엔티티를 생성합니다:

```java
@Entity
@Table(name = "projects")
public class Project {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, length = 255)
    private String name;
    
    // 새 컬럼 추가
    @Column(length = 500)
    private String description;  // 새로 추가된 컬럼
}
```

#### 2단계: Changelog 파일 작성

엔티티 변경사항을 반영한 changelog 파일을 작성합니다:

**파일:** `src/main/resources/db/changelog/v1/025-add-description-to-projects.yaml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 025-add-description-to-projects
      author: developer
      changes:
        - addColumn:
            tableName: projects
            columns:
              - column:
                  name: description
                  type: VARCHAR(500)
                  constraints:
                    nullable: true
      rollback:
        - dropColumn:
            tableName: projects
            columnName: description
```

#### 3단계: 마스터 파일 업데이트

마스터 changelog 파일에 새 파일을 추가합니다:

**파일:** `src/main/resources/db/changelog/db.changelog-master.yaml`

```yaml
databaseChangeLog:
  - include:
      file: db/changelog/v1/001-create-users-table.yaml
  # ... 기존 파일들 ...
  - include:
      file: db/changelog/v1/025-add-description-to-projects.yaml
```

#### 4단계: 앱 실행 (자동 마이그레이션)

애플리케이션을 실행하면 Liquibase가 자동으로 변경사항을 적용합니다:

```bash
./gradlew bootRun
```

**로그 확인:**
```
Liquibase: ChangeSet db/changelog/v1/025-add-description-to-projects.yaml::025-add-description-to-projects::developer ran successfully
```

#### 5단계: 데이터베이스 확인

변경사항이 제대로 적용되었는지 확인합니다:

```sql
-- 테이블 구조 확인
DESCRIBE projects;

-- ChangeSet 이력 확인
SELECT * FROM DATABASECHANGELOG 
WHERE ID = '025-add-description-to-projects';
```

#### 6단계: 테스트

애플리케이션 테스트를 실행하여 정상 동작을 확인합니다:

```bash
./gradlew test
```

## 2. 자주 사용하는 명령어

### 2.1 update: 변경사항 적용

가장 기본적인 명령어입니다. 아직 적용되지 않은 ChangeSet을 실행합니다.

**Spring Boot 자동 실행:**
```bash
./gradlew bootRun
```

**Gradle 플러그인 사용:**
```bash
./gradlew liquibaseUpdate
```

**Liquibase CLI 사용:**
```bash
liquibase update
```

**설명:**
- 앱 실행 시 자동으로 실행됩니다
- 별도 명령어는 개발/테스트 시에만 사용합니다

### 2.2 status: 적용 상태 확인

어떤 ChangeSet이 적용되었는지, 아직 적용되지 않았는지 확인합니다.

**Gradle 플러그인 사용:**
```bash
./gradlew liquibaseStatus
```

**출력 예시:**
```
2 changesets have not been applied to meetings@jdbc:mysql://localhost:3306/meetings
     db/changelog/v1/025-add-description-to-projects.yaml::025-add-description-to-projects::developer
     db/changelog/v1/026-add-tags-to-projects.yaml::026-add-tags-to-projects::developer
```

**Liquibase CLI 사용:**
```bash
liquibase status
```

### 2.3 rollback: 롤백 실행

이미 적용된 ChangeSet을 되돌립니다.

**Count 기반 롤백:**
```bash
# 최근 1개 ChangeSet 롤백
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=1

# 최근 3개 ChangeSet 롤백
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=3
```

**Tag 기반 롤백:**
```bash
# 태그 생성
./gradlew liquibaseTag -PliquibaseCommandValue=v1.0.0

# 태그까지 롤백
./gradlew liquibaseRollback -PliquibaseCommandValue=v1.0.0
```

**주의사항:**
- 롤백은 신중하게 실행해야 합니다
- 운영 환경에서는 반드시 백업 후 실행합니다

### 2.4 diff-changelog: DB 비교로 변경분 생성

두 데이터베이스를 비교하여 변경분을 changelog로 생성합니다.

**사용 시나리오:**
- 개발 중 임시로 만든 테이블을 changelog로 변환
- 엔티티 변경 후 실제 DB와 비교

**Gradle 플러그인 설정:**
```gradle
liquibase {
    activities {
        main {
            changeLogFile 'src/main/resources/db/changelog/db.changelog-master.yaml'
            url 'jdbc:mysql://localhost:3306/meetings'
            username 'meetings'
            password 'meetingspass'
        }
        diff {
            changeLogFile 'src/main/resources/db/changelog/diff-output.yaml'
            referenceUrl 'jdbc:mysql://localhost:3306/meetings_reference'
            referenceUsername 'meetings'
            referencePassword 'meetingspass'
        }
    }
}
```

**실행:**
```bash
./gradlew liquibaseDiffChangelog
```

**주의사항:**
- 생성된 changelog는 **초안**입니다
- 반드시 검토하고 수정한 후 사용해야 합니다
- 자동 생성물은 지저분할 수 있습니다

### 2.5 generate-changelog: 기존 DB에서 changelog 생성

기존 데이터베이스의 현재 상태를 changelog로 생성합니다.

**사용 시나리오:**
- 기존 프로젝트에 Liquibase를 도입할 때
- 수동으로 만든 테이블을 changelog로 변환

**Gradle 플러그인 설정:**
```gradle
liquibase {
    activities {
        generate {
            changeLogFile 'src/main/resources/db/changelog/generated-initial.yaml'
            url 'jdbc:mysql://localhost:3306/meetings'
            username 'meetings'
            password 'meetingspass'
        }
    }
}
```

**실행:**
```bash
./gradlew liquibaseGenerateChangelog
```

**주의사항:**
- 생성된 changelog는 **초안**입니다
- 반드시 검토하고 정리한 후 사용해야 합니다
- ChangeSet ID와 Author를 적절히 수정해야 합니다

### 2.6 validate: Changelog 검증

changelog 파일의 문법 오류를 확인합니다.

**Gradle 플러그인 사용:**
```bash
./gradlew liquibaseValidate
```

**설명:**
- 데이터베이스에 연결하지 않고 파일만 검증합니다
- 문법 오류를 빠르게 찾을 수 있습니다

### 2.7 clearCheckSums: 체크섬 재계산

ChangeSet의 체크섬을 재계산합니다. ChangeSet 내용을 수정한 후 필요합니다.

**주의사항:**
- 운영 환경에서는 신중하게 사용해야 합니다
- ChangeSet 내용을 수정하지 않는 것이 원칙입니다

**Gradle 플러그인 사용:**
```bash
./gradlew liquibaseClearCheckSums
```

## 3. 운영 환경 배포 시 주의사항

### 3.1 배포 전 체크리스트

운영 환경에 배포하기 전에 확인해야 할 사항:

- [ ] 모든 ChangeSet이 테스트 환경에서 정상 동작하는가?
- [ ] 롤백 방법이 정의되어 있는가?
- [ ] 데이터 손실 가능성이 있는가?
- [ ] 배포 시간이 적절한가? (사용자가 적은 시간)
- [ ] 백업이 준비되어 있는가?
- [ ] 롤백 계획이 수립되어 있는가?

### 3.2 배포 절차

1. **스테이징 환경 테스트**
   ```bash
   # 스테이징 환경에서 마이그레이션 실행
   SPRING_PROFILES_ACTIVE=staging ./gradlew bootRun
   ```

2. **백업 생성**
   ```bash
   # 운영 데이터베이스 백업
   mysqldump -u user -p database_name > backup_$(date +%Y%m%d).sql
   ```

3. **태그 생성** (중요한 마일스톤)
   ```bash
   ./gradlew liquibaseTag -PliquibaseCommandValue=release-v1.2.0
   ```

4. **운영 환경 배포**
   ```bash
   # 운영 환경에서 앱 실행 (자동 마이그레이션)
   SPRING_PROFILES_ACTIVE=production ./gradlew bootRun
   ```

5. **배포 후 확인**
   - 애플리케이션 정상 동작 확인
   - 데이터베이스 상태 확인
   - ChangeSet 이력 확인

### 3.3 문제 발생 시 대응

**문제 발견:**
1. 즉시 앱 중지 (필요한 경우)
2. 문제 분석
3. 롤백 결정

**롤백 실행:**
```bash
# 태그까지 롤백
./gradlew liquibaseRollback -PliquibaseCommandValue=release-v1.2.0

# 또는 Count 기반 롤백
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=1
```

**롤백 후:**
1. 데이터베이스 상태 확인
2. 애플리케이션 정상 동작 확인
3. 문제 원인 분석
4. 수정된 ChangeSet 작성
5. 다시 배포

## 4. 개발 팁

### 4.1 빠른 반복 개발

개발 중에는 빠르게 반복하는 것이 중요합니다:

```bash
# 1. Changelog 작성
# 2. 앱 실행
./gradlew bootRun

# 3. 문제 발견 시 롤백
./gradlew liquibaseRollbackCount -PliquibaseCommandValue=1

# 4. 수정 후 다시 실행
./gradlew bootRun
```

### 4.2 ChangeSet ID 관리

ChangeSet ID는 고유해야 합니다. 일관된 명명 규칙을 사용하세요:

**권장 형식:**
- `001-create-users-table`
- `002-add-phone-number`
- `003-create-companies-table`

**순서 번호 사용:**
- 파일명과 ChangeSet ID에 같은 번호 사용
- 순서가 명확하게 보입니다

### 4.3 Author 관리

Author는 보통 개발자 이름을 사용합니다:

```yaml
- changeSet:
    id: 025-add-description
    author: developer  # 또는 실제 이름: john, jane 등
```

팀 프로젝트에서는 실제 이름을 사용하는 것이 좋습니다.

## 5. 자주 발생하는 문제와 해결

### 5.1 ChangeSet이 중복 실행됨

**증상:**
```
liquibase.exception.DatabaseException: Duplicate entry
```

**원인:**
- ChangeSet ID가 중복됨
- ChangeSet 내용이 변경되어 체크섬이 달라짐

**해결:**
- ChangeSet ID를 고유하게 유지
- ChangeSet 내용을 수정하지 않음 (새 ChangeSet 작성)

### 5.2 Precondition 실패

**증상:**
```
liquibase.exception.PreconditionFailedException
```

**원인:**
- Precondition 조건이 맞지 않음

**해결:**
- Precondition 조건 확인
- `onFail: MARK_RAN` 사용 고려

### 5.3 데이터베이스 연결 실패

**증상:**
```
liquibase.exception.DatabaseException: Connection refused
```

**원인:**
- 데이터베이스가 실행되지 않음
- 연결 정보가 잘못됨

**해결:**
- 데이터베이스 실행 상태 확인
- 연결 정보 확인 (`application.yaml`)

## 6. 정리

이번 장에서는 실전 워크플로우와 자주 사용하는 명령어를 정리했습니다:

1. **개발 흐름**: 엔티티 변경 → Changelog 작성 → 마스터 업데이트 → 앱 실행 → 확인 → 테스트
2. **주요 명령어**: update, status, rollback, diff-changelog, generate-changelog
3. **운영 배포**: 체크리스트, 배포 절차, 문제 대응
4. **개발 팁**: 빠른 반복, ID 관리, Author 관리

**핵심 포인트:**
- Spring Boot는 앱 실행 시 자동으로 마이그레이션을 실행합니다
- 개발 중에는 빠르게 반복하며 테스트합니다
- 운영 환경에서는 신중하게 배포하고 롤백 계획을 수립합니다
- ChangeSet ID는 고유하게 유지하고 내용을 수정하지 않습니다

다음 장에서는 고급 주제와 베스트 프랙티스를 다루겠습니다.
