# P Join · 데이터베이스 ERD

P Join의 논리 데이터 모델은 아래 ERD의 핵심 테이블 16개를 기준으로 합니다. 기술 스택은 `project_tech_stacks` 연결 테이블에서 프로젝트와 카탈로그를 연결합니다. 기능을 구체화하는 데 필요한 필드는 첨부 ERD의 기본 구조를 유지하며 추가했습니다. 저장 필드는 snake_case를 사용하고 API 필드와의 차이는 [API 매핑 및 결정 항목](#api-mapping)에 정리합니다.

화면 ID는 [정보 구조 및 화면 명세](02_ia.md), API 계약은 [API 레퍼런스](08_api_reference.md#api-contract)와 [p-join-api ERD 검토](../p-join-api/index.html#erd)를 참고합니다.

## ERD

```mermaid
erDiagram
    users ||--o{ projects : owns
    users ||--o{ user_external_accounts : links
    users ||--o{ applications : submits
    users ||--o{ applications : handles
    projects ||--o{ applications : receives
    users ||--o{ project_members : joins
    projects ||--o{ project_members : includes
    users ||--o{ bookmarks : saves
    projects ||--o{ bookmarks : is_saved
    users ||--o{ likes : reacts
    projects ||--o{ likes : receives
    projects ||--o{ project_tech_stacks : uses
    tech_stacks ||--o{ project_tech_stacks : selected_as
    users ||--o{ notifications : receives
    users o|--o{ notifications : triggers

    users {
        uuid id PK
        string login_id UK
        string email UK
        string nickname UK
        string password_hash
        string profile_image_key
        string bio
        string portfolio_url
        string status
        datetime created_at
        datetime updated_at
        datetime withdrawn_at
    }
    user_external_accounts {
        uuid id PK
        uuid user_id FK
        string provider
        string provider_user_id
        string status
        datetime connected_at
        datetime disconnected_at
        datetime created_at
        datetime updated_at
    }
    projects {
        uuid id PK
        uuid owner_id FK
        string title
        text description
        string detail_title
        text detail_description
        string cover_image_key
        date recruitment_end_date
        date project_start_date
        date project_end_date
        json collaboration_links
        string lifecycle_status
        int version
        json weekly_goals
        uuid goals_updated_by FK
        datetime goals_updated_at
        datetime created_at
        datetime updated_at
    }
    applications {
        uuid id PK
        uuid project_id FK
        uuid applicant_id FK
        uuid owner_participant_id FK
        text comment
        datetime privacy_consent_at
        string privacy_consent_version
        string status
        uuid handled_by FK
        datetime handled_at
        datetime created_at
        datetime updated_at
    }
    project_members {
        uuid project_id PK, FK
        uuid user_id PK, FK
        string role
        datetime joined_at
    }
    bookmarks {
        uuid user_id PK, FK
        uuid project_id PK, FK
        datetime created_at
    }
    likes {
        uuid user_id PK, FK
        uuid project_id PK, FK
        datetime created_at
    }
    tech_stacks {
        uuid id PK
        string name UK
        string search_keywords
        string logo_url
        datetime created_at
    }
    project_tech_stacks {
        uuid project_id PK, FK
        uuid tech_stack_id PK, FK
        int display_order
    }
    notifications {
        uuid id PK
        uuid recipient_id FK
        uuid actor_id FK
        string type
        string message
        string target_url
        string event_id
        string target_type
        uuid target_id
        datetime read_at
        datetime created_at
        datetime expires_at
    }
```

## 테이블 관계

| 영역 | 관계 | 규칙 |
| --- | --- | --- |
| 사용자·인증 | `users 1 — N user_external_accounts` | Google 가입·로그인 식별자. Google 기존 계정 연동은 제공하지 않음 |
| 프로젝트·팀 | `users 1 — N projects; users N — M projects via project_members` | 소유자는 반드시 같은 프로젝트의 멤버 |
| 프로젝트 기술 | `projects N — M tech_stacks via project_tech_stacks` | 기술 ID에 DB 외래 키를 적용하고 `display_order`로 표시 순서를 관리 |
| 지원 | `users 1 — N applications N — 1 projects` | 프로젝트·지원자당 현재 지원 한 행 |
| 반응 | `users N — M projects via likes / bookmarks` | 각각 사용자·프로젝트 복합 키 |
| 주간 목표 | `projects.weekly_goals` | 현재 주 목표만 프로젝트에 저장 |
| 알림 | `users 1 — N notifications` | 사용자별 읽음 및 만료 |

S11 최근 활동은 P Join의 현재 지원 상태와 최근 목표 수정 정보를 합쳐 조회합니다. 원본 종류와 ID를 조합해 항목을 식별합니다. 삭제되거나 덮어쓴 항목의 전체 변경 이력은 별도로 저장하지 않습니다. 지원 활동의 노출 항목과 조회 권한은 미정입니다.

### 프로젝트 삭제

- 프로젝트를 물리 삭제할 때 `applications`, `project_members`, `likes`, `bookmarks`, `project_tech_stacks`를 함께 삭제합니다.
- 사용자 외부 계정(`user_external_accounts`)과 기술 카탈로그(`tech_stacks`)는 유지합니다. 프로젝트나 해당 지원 내역을 이동 대상으로 삼는 알림은 기존 만료 정책을 따릅니다.

### FK 삭제 규칙

| 참조되는 부모 | 부모를 참조하는 자식 | ON DELETE |
| --- | --- | --- |
| `projects` | `applications`, `project_members`, `likes`, `bookmarks`, `project_tech_stacks` | `CASCADE` |
| `tech_stacks` | `project_tech_stacks` | 카탈로그 물리 삭제 도입 시 `RESTRICT` |

회원 탈퇴는 상태 변경이므로 FK 삭제 규칙이 실행되지 않습니다. 알림의 `target_type`·`target_id`는 이동 대상 참조이며, 삭제된 대상을 향하는 링크는 API에서 비활성화합니다.

### 개별 삭제와 상태 변경

| 동작 | 처리 |
| --- | --- |
| 좋아요·북마크 취소 | 해당 사용자와 프로젝트의 연결 행만 물리 삭제 |
| 프로젝트 기술 선택 해제 | `project_tech_stacks` 행만 물리 삭제하고 기술 카탈로그 유지 |
| 팀 나가기·강퇴 | `project_members` 행만 물리 삭제하고 지원 기록 유지. 강퇴는 자발적 탈퇴와 구별할 수 있도록 이력을 보존. 현재 소유자의 멤버 행은 소유권 이전 후 삭제 |
| 읽은 알림 삭제·30일 만료 | 해당 `notifications` 행 물리 삭제 |
| 지원 취소 | `applications` 행을 유지하고 상태를 `cancelled`로 변경 |
| 회원 탈퇴 | `users.status`를 `withdrawn`으로 변경하고 `withdrawn_at` 기록. 연결된 기록은 보존 |

## 테이블 정의

PK는 기본 키, FK는 외래 키, UNIQUE는 유일 제약을 뜻합니다.

### `users` · 사용자와 공개 프로필

관련 화면 S03–S05, S10–S12

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `id` | UUID PK | 사용자 식별자 |
| `login_id` | string NULL, UNIQUE | 로컬 로그인 ID; Google 전용 계정은 비어 있을 수 있음 |
| `email` | string NULL, UNIQUE | 앞뒤 공백을 제거하고 대소문자를 구분하지 않는 값으로 정규화. 외부 제공자의 이메일 제공 여부에 따라 NULL 가능 |
| `password_hash` | string NULL | 로컬 인증이 있을 때만 저장; 평문 금지 |
| `nickname` | string NULL, UNIQUE | 활성 계정은 앞뒤 공백 제거 후 2–20자. 대소문자를 구분하지 않는 고유성 보장. 탈퇴 계정의 개인정보 정리 시 NULL |
| `bio` | text NULL | 소개글 |
| `portfolio_url` | string NULL | 외부 포트폴리오 URL |
| `profile_image_key` | string NULL | 업로드 객체 식별자; 공개 URL은 응답에서 생성 |
| `status` | enum NOT NULL | active \| withdrawn |
| `created_at / updated_at` | timestamp NOT NULL | 생성 및 수정 시각 |
| `withdrawn_at` | timestamp NULL | 탈퇴 시각 |
| `personal_data_purged_at` | timestamp NULL | DB 개인정보와 외부 계정 연결 정리 완료 시각 |
| `pending_avatar_deletion_key` | string NULL | 삭제 재시도 대상 프로필 사진의 객체 키 |

탈퇴 시각부터 30일간 개인정보를 보관한 후 해당 값을 `NULL` 또는 적절한 방식으로 파기합니다. 로그인 ID·이메일·닉네임·소개·프로필 링크·사진·비밀번호 해시가 정리 대상입니다. 닉네임은 탈퇴 계정의 정리 시 NULL로 변경합니다. 기술 스택은 빈 목록으로 변경합니다. DB 개인정보와 외부 계정 연결을 정리할 때 사진 객체 키를 `pending_avatar_deletion_key`에 기록하고 `personal_data_purged_at`에 DB 정리 완료 시각을 기록합니다. 이후 사진 파일 삭제에 성공하면 보류된 키를 NULL로 지우고, 실패하면 키를 유지해 다음 정리 작업에서 재시도합니다. 따라서 DB 정리가 완료된 후에도 사진 파일 삭제가 보류될 수 있습니다.

- 회원은 소프트 삭제하여 `status=withdrawn`, `withdrawn_at`을 기록한다. 탈퇴 즉시 로그인 차단 및 전체 세션 무효화를 수행한다. 30일 후 로그인 ID·이메일·닉네임·소개·프로필 링크·사진·비밀번호 해시를 NULL 또는 적절한 방식으로 파기한다.
- 탈퇴 직후에는 기존 로그인 ID의 고유값이 남아 있을 수 있으나, 30일 후 개인정보 정리와 고유값 해제가 완료되면 다른 계정에서 해당 ID를 재사용하도록 한다. 새 계정은 과거 계정의 권한·이력과 연결되지 않는다.
- 30일 후 탈퇴 계정의 이메일 정리와 유일성 제약 해제가 완료되면 새 회원가입에서 이메일을 재사용할 수 있다. 새 계정은 탈퇴 계정의 과거 활동과 연결되지 않는다. 단, 이메일 소유권 미인증 정책으로 인해 주소 선점 문제가 있을 수 있다.
- 탈퇴 계정의 닉네임 정리가 완료된 뒤 동일 닉네임 재사용을 허용한다. 중복 여부는 대소문자 구분 없이 검사하며, 이전 계정의 프로필·작성물 권한을 새 계정으로 승계하지 않는다.

### `sessions` · PostgreSQL 세션 저장소

- 앱 데이터베이스 내부에 별도 `sessions` 테이블을 둔다. 사용자 계정과 세션을 같은 테이블에 섞지 않는다. 세션 저장소 라이브러리의 스키마 요구사항과 충돌하지 않게 구성한다.
- 세션 테이블 생성·변경은 앱의 Prisma 마이그레이션으로 관리한다. 운영 환경에서는 세션 저장소 라이브러리의 자동 테이블 생성을 비활성화해 배포 시 스키마 변경을 통제한다.
- 인증에 필요한 최소값인 **`userId`, `authVersion`, `loginAt`, `lastActivityAt`**과 필요 시 CSRF 검증 정보를 저장한다. 비밀번호 원문·비밀번호 해시·이메일 원문은 세션에 중복 저장하지 않는다. 세션 ID는 추측 불가능한 난수로 발급한다.

### `user_external_accounts` · Google 및 GitHub 계정 식별자

하나의 외부 계정은 한 P Join 계정에만 연결합니다. 회원 탈퇴 후 30일간 기존 연결 행을 유지하여 신규 연결을 제한하고, 개인정보 정리 시 연결 행을 삭제하여 같은 Google 계정을 새 P Join 계정에서 재사용할 수 있게 합니다. 새 계정은 탈퇴 계정의 권한과 이력을 승계하지 않습니다.

관련 화면 S03, S04

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `id` | UUID PK | 외부 계정 연결 식별자 |
| `user_id` | UUID FK → users.id | 계정 소유자 |
| `provider` | enum NOT NULL | google(가입·로그인), github(대표 프로젝트) |
| `provider_user_id` | string NOT NULL | 제공자의 불변 사용자 ID |
| `provider_login` | string NULL | GitHub 연결 시 사용자명 |
| `selection_version` | integer NOT NULL DEFAULT 0 | GitHub 대표 프로젝트 동시 저장 검사 |
| `status` | enum NOT NULL | connected \| expired \| disconnected |
| `connected_at` | timestamp NOT NULL | 최초 연결 시각 |
| `disconnected_at` | timestamp NULL | 만료 또는 연결 해제 시각 |
| `created_at / updated_at` | timestamp NOT NULL | 생성 및 수정 시각 |

- `(provider, provider_user_id)`를 유일하게 유지하여 같은 Google 계정이 여러 P Join 계정에 동시에 연결되지 않게 한다.
- `(user_id, provider)`를 유일하게 유지하여 한 사용자가 Google 계정을 여러 개 연결하지 못하게 한다.
- `connected` 상태에서는 `disconnected_at`이 비어 있어야 하고, `expired` 또는 `disconnected` 상태에서는 해제 시각이 있어야 한다.
- 회원 탈퇴만으로 연결 상태를 변경하거나 행을 삭제하지 않는다. 탈퇴 후 30일이 지난 개인정보 정리 작업에서 행을 삭제하며, 삭제 후 같은 Google 식별자를 새 내부 사용자 ID에 연결할 수 있다.
- OAuth 토큰과 자격 증명은 저장하지 않는다. GitHub 연결 해제 시 해당 연결과 대표 프로젝트 행을 함께 삭제한다.

### `github_authorizations` · GitHub 일회용 승인 요청

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `session_id` | UUID PK, FK → sessions.id | 시작한 세션. 세션 삭제 시 함께 삭제 |
| `state` | string UNIQUE | 콜백 검증 값 |
| `code_verifier` | string NOT NULL | PKCE 검증 값 |
| `expires_at` | timestamp NOT NULL | 유효 기간은 10분 |
| `used` | boolean NOT NULL | 콜백이 요청을 선점했는지 여부 |

### `github_repositories` · 프로필 대표 프로젝트

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `id` | UUID PK | 대표 프로젝트 선택 식별자 |
| `account_id` | UUID FK → user_external_accounts.id | GitHub 연결. 연결 삭제 시 함께 삭제 |
| `repository_id` | string NOT NULL | 이름과 무관한 GitHub 저장소 ID |
| `position` | integer NOT NULL, 0~2 | 카드 표시 순서 |
| `name`, `url` | string NOT NULL | 공개 저장소 이름과 링크 |
| `description`, `language` | string NULL | 저장소 설명과 주요 언어 |
| `last_verified_at` | timestamp NOT NULL | 공개 상태와 소유권을 마지막으로 확인한 시각 |
| `next_check_at` | timestamp NOT NULL | 다음 동기화 시각 |
| `unavailable_at` | timestamp NULL | 삭제·비공개·소유권 이전을 확인한 시각 |

- `(account_id, repository_id)`와 `(account_id, position)`은 각각 유일하다. 선택을 교체할 때 계정의 `selection_version`을 검사하고 같은 트랜잭션에서 증가시킨다. 동기화가 저장소를 사용 불가로 확인할 때도 버전을 증가시켜 이전 검증 결과로 카드가 다시 노출되지 않게 한다.
- `unavailable_at`이 설정됐거나 마지막 확인 후 24시간이 지난 카드는 공개 응답에서 숨긴다.

### `tech_stacks` · 검색 가능한 기술 카탈로그

관련 화면 S01, S05, S07, S09

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `id` | UUID PK | 기술 식별자 |
| `name` | string NOT NULL, UNIQUE | 표준 표시명 |
| `search_keywords` | text NULL | 검색 별칭 |
| `logo_url` | string NULL | 공식 로고 주소 |
| `created_at` | timestamp NOT NULL | 생성 시각 |

### `project_tech_stacks` · 프로젝트와 기술 스택 연결

관련 화면 S01, S07–S09

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `project_id` | UUID PK, FK → projects.id | 기술을 사용하는 프로젝트 |
| `tech_stack_id` | UUID PK, FK → tech_stacks.id | 프로젝트에서 선택한 기술 |
| `display_order` | int NOT NULL, DEFAULT 0 | 프로젝트 화면에 표시할 순서 |

프로젝트와 기술 스택은 다대다 관계입니다. 복합 기본 키로 같은 기술의 중복 연결을 막고, 기술 검색은 연결 테이블을 기준으로 처리합니다.

### `projects` · 프로젝트 기본 정보와 모집 기간

관련 화면 S01, S02, S07–S09

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `id` | UUID PK | 프로젝트 식별자 |
| `owner_id` | UUID FK → users.id, NOT NULL | 현재 소유자; 프로젝트 멤버여야 함 |
| `title` | string NOT NULL | 프로젝트 제목 |
| `description` | text NOT NULL | 상세 설명; 목록 요약은 이 값에서 파생 |
| `detail_title / detail_description` | string NULL / text NULL | 프로젝트 상세 페이지의 세부 제목과 설명 |
| `cover_image_key` | string NULL | 업로드 객체 식별자; 공개 URL은 응답에서 생성 |
| `recruitment_end_date` | date NULL | 비어 있으면 상시 모집 |
| `project_start_date / project_end_date` | date NULL | 프로젝트 기간. 두 날짜가 있으면 시작일 ≤ 종료일 |
| `collaboration_links` | JSON 배열 | 제목과 링크를 최대 4개 저장. 미설정은 빈 배열 |
| `lifecycle_status` | enum NOT NULL | active \| completed \| stopped; 완료·중단 프로젝트는 지원 불가 |
| `created_at / updated_at` | timestamp NOT NULL | 생성 및 수정 시각 |
| `version` **제안** | int | 낙관적 잠금을 도입하면 수정·상태 전이에 사용 |
| `weekly_goals` | JSON object NULL | 현재 주 목표: {weekStartDate, items:[string]}; 이전 주 목표는 저장하지 않음. |
| `goals_updated_by / goals_updated_at` | UUID NULL / timestamp NULL | 최근 목표 수정자와 수정 시각; 활동 표시용. |

### `applications` · 프로젝트별 지원 현황

관련 화면 S02, S06, S08, S10

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `id` | UUID PK | 지원 식별자 |
| `project_id` | UUID FK → projects.id | 대상 프로젝트 |
| `applicant_id` | UUID FK → users.id | 지원자 |
| `owner_participant_id` | UUID FK → users.id, NOT NULL | 지원 당시 오너 스냅샷. 이후 소유권 이전으로 바꾸지 않음 |
| `comment` | text NOT NULL | 공백만 입력 불가 |
| `privacy_consent_at` | timestamp NOT NULL | 지원 제출 시 서버가 기록한 동의 시각 |
| `privacy_consent_version` | string NOT NULL | 지원 제출 시 서버가 적용한 동의 문서 버전 |
| `status` | enum NOT NULL | pending \| approved \| rejected \| cancelled |
| `handled_by` | UUID NULL, FK → users.id | 승인·거절 처리자 |
| `handled_at` | timestamp NULL | 승인·거절 처리 시각 |
| `created_at / updated_at` | timestamp NOT NULL | 최초 지원·현재 상태 수정 시각 |

S10은 현재 승인 멤버와 지원 이력을 함께 조회합니다. 강퇴 시 기존 지원 기록은 보존하고, 명시적인 강퇴 이력을 조회할 수 있어야 합니다.

### `project_members` · 현재 프로젝트 멤버

관련 화면 S06, S08, S10–S12

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `project_id` | UUID PK, FK → projects.id | 프로젝트 |
| `user_id` | UUID PK, FK → users.id | 참여 사용자 |
| `joined_at` | timestamp NOT NULL | 가입 또는 승인 시각 |
| `role` **제안** | enum | API의 `OWNER`·`MEMBER`. 저장하거나 `projects.owner_id`에서 계산할지 결정 필요 |

### `likes` / `bookmarks` · 좋아요와 북마크

회원 탈퇴 시 기존 `likes` 행은 유지합니다.

관련 화면 S01, S02, S06

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `user_id` | UUID PK, FK → users.id | 사용자 |
| `project_id` | UUID PK, FK → projects.id | 대상 프로젝트 |
| `created_at` | timestamp NOT NULL | 반응 생성 시각 |

### `notifications` · 사용자별 알림

관련 화면 S01, S15

| 필드 | 타입·제약 | 설명 |
| --- | --- | --- |
| `id` | UUID PK | 알림 식별자 |
| `recipient_id` | UUID FK → users.id | 수신자 |
| `actor_id` | UUID NULL, FK → users.id | 행위자; 시스템 알림은 NULL |
| `type` | string NOT NULL | 알림 유형 |
| `message` | string | 생성 시 확정된 안내 문구 |
| `target_url` | string | 서버가 생성한 앱 내부 경로 |
| `event_id` | string | 지원 상태 변경 사건 식별자. 재시도 시 같은 값 사용 |
| `target_type / target_id` | string / UUID NULL | 앱 내부 이동 대상; 허용 목록으로 검증 |
| `read_at` | timestamp NULL | NULL은 읽지 않음 |
| `created_at / expires_at` | timestamp NOT NULL | 생성 및 만료 시각; 보관 30일 |

- 알림을 만들 때 완성된 `message` 문자열을 저장한다. 이후 프로젝트명이나 닉네임이 수정되어도 기존 알림 문구를 무조건 다시 계산하지 않는다. 단, 개인정보 파기 대상 문자열이 남았다면 정리 정책이 우선한다.
- 알림 생성 시 서버에서 만든 **`targetUrl`**을 저장한다. 프론트가 임의 외부 URL을 생성하거나 입력값 그대로 링크로 사용하지 않도록 한다. 링크를 눌렀을 때 대상 존재·현재 권한을 재검증한다.

## 유일 제약과 인덱스

| 대상 | 제약·인덱스 제안 | 목적 |
| --- | --- | --- |
| users | login_id·email·nickname 각각 유일; NULL 자격 허용 | Google 가입자는 ID·비밀번호 없이 가입 |
| user_external_accounts | (provider, provider_user_id) 유일; (user_id, provider) 유일 | Google 식별자 중복 방지 |
| applications | (project_id, applicant_id) 유일; (project_id, status, created_at) 인덱스 | 중복 지원 방지와 목록 조회 |
| project_members · 연결·반응 | project_members, likes, bookmarks는 각 두 FK의 복합 PK | 중복 방지 |
| notifications | (event_id, recipient_id) UNIQUE | 같은 지원 이벤트의 수신자별 알림 중복 방지 |
| notifications | notifications(recipient_id, read_at, created_at) | 알림 조회 |

`project_tech_stacks`는 기술 선택을 행 단위로 저장하므로 외래 키와 복합 기본 키가 참조 무결성 및 중복 방지를 담당합니다. 프로젝트별 기술 다중 검색은 연결 테이블에서 선택한 모든 기술 ID와 일치하는 프로젝트를 찾습니다.


<a id="api-mapping"></a>

## API 매핑 및 결정 항목

| 영역 | API 계약과 저장 모델 |
| --- | --- |
| 사용자 | `avatarUrl`은 `profile_image_key`로 만든 공개 URL에 대응합니다. `websiteUrl`과 기존 `portfolio_url`을 같은 필드로 다룰지 결정해야 합니다. |
| 지원 | API의 `ACCEPTED`는 기존 ERD의 `approved`에 해당합니다. 승인 시 지원 상태 갱신과 멤버 등록은 같은 트랜잭션에서 처리하는 안입니다. 재지원과 대량 거절의 조건은 검토 중입니다. |
| 멤버 | `OWNER`·`MEMBER` 권한과 소유권 이전을 정할 때 `projects.owner_id`가 같은 프로젝트의 멤버를 가리키도록 유지합니다. |
| 프로젝트 | `version`은 추가 제안입니다. 모집 기간으로 계산하는 상태와 생명주기 전이의 관계를 확정해야 합니다. |
| 알림 | API는 `message`와 `targetUrl`을 반환합니다. 완성된 문구와 허용된 내부 경로를 생성 시 저장합니다. 대상 참조는 삭제 여부 확인에 사용합니다. 30일 만료와 읽은 알림의 개별 삭제 정책을 적용합니다. |
| 프로젝트 1:1 채팅 | 지원 건별 채팅과 공고주·현재 멤버 채팅을 지원합니다. 참여자 변경, 메시지 스키마, 보존 및 FK 삭제 정책은 상세 설계에서 결정합니다. |
