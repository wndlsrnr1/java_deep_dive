# Liquibase 튜토리얼 - 서론 및 기본 개념

## 1. Liquibase란 무엇인가?

**Liquibase**는 데이터베이스 스키마 변경을 버전 관리하고 자동화하는 도구입니다. 마치 Git이 소스 코드의 변경 이력을 관리하듯이, Liquibase는 데이터베이스 스키마의 변경 이력을 관리합니다.

### 1.1 왜 Liquibase를 사용하는가?

프로젝트를 진행하다 보면 데이터베이스 구조를 변경해야 할 때가 많습니다. 예를 들어:
- 새로운 테이블을 추가해야 할 때
- 기존 테이블에 컬럼을 추가하거나 삭제해야 할 때
- 인덱스를 추가하거나 수정해야 할 때
- 데이터를 마이그레이션해야 할 때

이런 변경사항을 **수동으로 SQL을 실행**하면 문제가 발생할 수 있습니다:
- 어떤 변경이 이미 적용되었는지 기억하기 어렵습니다
- 팀원마다 다른 순서로 변경을 적용할 수 있습니다
- 운영 환경과 개발 환경이 달라질 수 있습니다
- 롤백이 어렵습니다

Liquibase는 이런 문제를 해결합니다. **모든 데이터베이스 변경을 파일로 기록**하고, **자동으로 적용**하며, **이력을 추적**합니다.

### 1.2 Django Migration과의 비교

Python의 Django 프레임워크를 사용해본 경험이 있다면, Liquibase는 Django의 `migration` 시스템과 매우 유사합니다.

**Django Migration:**
```python
# Django는 모델 변경을 감지하여 자동으로 migration 파일 생성
python manage.py makemigrations
python manage.py migrate
```

**Liquibase:**
```bash
# Liquibase는 changelog 파일을 작성하고 자동으로 적용
# Spring Boot는 앱 시작 시 자동으로 변경사항 적용
```

차이점은 Django가 모델 변경을 **자동으로 감지**하여 migration 파일을 생성하는 반면, Liquibase는 개발자가 **직접 changelog 파일을 작성**한다는 점입니다. 이는 더 명시적이고 제어 가능한 접근 방식입니다.

## 2. 프로젝트 환경

이 튜토리얼은 다음 환경을 기준으로 작성되었습니다:

- **프레임워크**: Spring Boot 3.4.12
- **언어**: Java 17
- **빌드 도구**: Gradle 8.5
- **데이터베이스**: MySQL 8.0
- **마이그레이션 도구**: Liquibase

이 조합은 현대적인 Java 웹 애플리케이션 개발에서 널리 사용되는 표준 스택입니다.

## 3. ChangeSet이란?

**ChangeSet**은 Liquibase에서 데이터베이스 변경의 **최소 단위**입니다. 하나의 ChangeSet은 하나의 논리적인 변경 작업을 나타냅니다.

예를 들어:
- "users 테이블 생성" → 하나의 ChangeSet
- "users 테이블에 phone_number 컬럼 추가" → 하나의 ChangeSet
- "users 테이블에 email 인덱스 추가" → 하나의 ChangeSet

### 3.1 ChangeSet의 구성 요소

각 ChangeSet은 다음 정보를 포함합니다:

1. **id**: ChangeSet의 고유 식별자 (같은 파일 내에서 유일해야 함)
2. **author**: ChangeSet을 작성한 사람 (보통 개발자 이름)
3. **changes**: 실제 수행할 변경 작업들

예시:
```yaml
databaseChangeLog:
  - changeSet:
      id: 1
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
```

### 3.2 ChangeSet의 실행 원리

Liquibase는 데이터베이스에 `DATABASECHANGELOG` 테이블을 생성하여, **어떤 ChangeSet이 이미 적용되었는지** 추적합니다. 

앱이 시작될 때:
1. Liquibase는 `DATABASECHANGELOG` 테이블을 확인합니다
2. 아직 적용되지 않은 ChangeSet을 찾습니다
3. 해당 ChangeSet들을 순서대로 실행합니다
4. 실행된 ChangeSet의 정보를 `DATABASECHANGELOG` 테이블에 기록합니다

따라서 **같은 ChangeSet은 한 번만 실행**됩니다. 이미 적용된 ChangeSet은 다시 실행되지 않습니다.

## 4. Changelog 마스터 파일

프로젝트가 커지면 여러 개의 changelog 파일이 필요할 수 있습니다. 예를 들어:
- `001-create-users-table.yaml`
- `002-add-phone-number.yaml`
- `003-create-companies-table.yaml`

이런 여러 파일을 관리하기 위해 **마스터 changelog 파일**을 사용합니다. 마스터 파일은 다른 changelog 파일들을 참조하는 역할을 합니다.

### 4.1 마스터 파일 구조

기본적으로 Spring Boot는 `db/changelog/db.changelog-master.yaml` 파일을 마스터 파일로 인식합니다.

예시:
```yaml
databaseChangeLog:
  - include:
      file: db/changelog/v1/001-create-users-table.yaml
  - include:
      file: db/changelog/v1/002-add-phone-number.yaml
  - include:
      file: db/changelog/v1/003-create-companies-table.yaml
```

이렇게 하면 Liquibase는 마스터 파일을 읽고, 포함된 모든 changelog 파일을 순서대로 실행합니다.

## 5. YAML 포맷 기본 문법

Liquibase는 여러 포맷을 지원합니다 (YAML, XML, JSON, SQL). 이 튜토리얼에서는 **YAML 포맷**을 사용합니다. YAML은 가독성이 좋고 작성하기 쉽기 때문입니다.

### 5.1 YAML 기본 구조

YAML은 들여쓰기로 구조를 표현합니다. 들여쓰기는 **스페이스 2개** 또는 **4개**를 사용합니다 (일관성 있게 하나만 사용).

```yaml
databaseChangeLog:          # 최상위 요소
  - changeSet:              # 리스트 항목 (하이픈으로 시작)
      id: 1                 # 키-값 쌍
      author: developer
      changes:              # 중첩된 구조
        - createTable:
            tableName: users
            columns:
              - column:
                  name: id
                  type: BIGINT
```

### 5.2 주의사항

1. **들여쓰기 일관성**: 같은 레벨은 같은 들여쓰기를 사용해야 합니다
2. **하이픈 사용**: 리스트 항목은 하이픈(`-`)으로 시작합니다
3. **콜론 뒤 공백**: `key: value` 형식에서 콜론 뒤에 공백이 필요합니다

잘못된 예:
```yaml
databaseChangeLog:
- changeSet:  # 하이픈과 changeSet이 같은 레벨이면 안 됨
    id:1      # 콜론 뒤에 공백이 없음
```

올바른 예:
```yaml
databaseChangeLog:
  - changeSet:
      id: 1
```

## 6. Liquibase 실행 시점

Spring Boot는 **애플리케이션이 시작될 때** 자동으로 Liquibase를 실행합니다. 별도의 명령어를 실행할 필요가 없습니다.

### 6.1 자동 실행 흐름

1. Spring Boot 애플리케이션 시작
2. 데이터베이스 연결 설정
3. Liquibase 자동 실행
   - `DATABASECHANGELOG` 테이블이 없으면 생성
   - 아직 적용되지 않은 ChangeSet 확인
   - 순서대로 ChangeSet 실행
   - 실행 결과를 `DATABASECHANGELOG` 테이블에 기록
4. 애플리케이션 정상 시작

### 6.2 수동 실행 (선택사항)

개발 중에는 앱을 실행하지 않고도 마이그레이션을 테스트하고 싶을 수 있습니다. 이 경우 Gradle 플러그인이나 Liquibase CLI를 사용할 수 있습니다. 이는 나중에 "실전 워크플로우" 섹션에서 자세히 다룹니다.

## 7. 정리

이번 장에서는 Liquibase의 기본 개념을 배웠습니다:

- **Liquibase**: 데이터베이스 스키마 변경을 버전 관리하는 도구
- **ChangeSet**: 데이터베이스 변경의 최소 단위
- **Changelog 마스터 파일**: 여러 changelog 파일을 관리하는 중앙 파일
- **YAML 포맷**: 가독성 좋은 changelog 작성 형식
- **자동 실행**: Spring Boot가 앱 시작 시 자동으로 Liquibase 실행

다음 장에서는 실제로 프로젝트에 Liquibase를 설정하는 방법을 배우겠습니다.
