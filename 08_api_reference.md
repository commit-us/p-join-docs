# P Join · API 레퍼런스

P Join의 팀 검토용 HTTP API 설계입니다. 요청·응답 필드, 예시와 화면별 담당 정보는 [p-join-api 카탈로그](../p-join-api/index.html#catalog)에서 확인합니다. 데이터 관계는 [ERD](07_erd.md), 화면 ID는 [IA](02_ia.md)를 참고합니다.

- [공통 API 계약](#api-contract)
- [API 목록](#endpoint-list)
- [대체된 API](#replaced-endpoints)
- [ERD 검토](#schema-review)
- [팀 합의 항목](#open-decisions)

<a id="api-contract"></a>

## 공통 API 계약

> **팀 합의 완료 (2026-11-25)** 아래 인증·보안·오류·세션 처리 규칙은 P Join의 **내부 API 전체에 적용하는 공통 계약**입니다. 개별 API의 이전 예시와 충돌하면 이 공통 계약을 우선하며, 카탈로그의 상세 예시도 이에 맞춰 동기화해야 합니다.

- **경로 표준 (미확정)** 일반 API는 `/api`를 사용하며 S11 명세에는 루트 상대 경로가 포함됩니다. 배포 호스트와 경로 표준은 별도 팀 합의 항목입니다.
- **① 인증 방식 (확정)** 로그인 필수인 모든 P Join API(프로젝트·지원·멤버·북마크·좋아요·알림 포함)는 **HttpOnly 세션 쿠키**로 인증합니다. 공개 API는 비로그인 접근을 허용합니다. Express 세션과 PostgreSQL 세션 저장소는 기존 구현 제안으로 유지합니다.
- **② CSRF 보호 (확정)** 세션 쿠키를 사용하는 상태 변경 요청(`POST`·`PUT`·`PATCH`·`DELETE`)은 **CSRF 토큰과 Origin 검증**을 적용합니다. OAuth 콜백은 `state`를 검증합니다. 클라이언트는 GET /api/auth/csrf-token으로 토큰을 받고 상태 변경 요청에 X-CSRF-Token 헤더를 보냅니다.
- **③ 인증·인가 오류 (확정)** 세션이 없거나 만료된 경우 **HTTP 401 + `UNAUTHENTICATED`**, 로그인은 됐으나 작업 권한이 없는 경우 **HTTP 403 + `FORBIDDEN`**을 사용합니다. 로그인 실패 시의 `INVALID_CREDENTIALS` 같은 개별 도메인 오류는 별개로 유지합니다. 리소스 존재 여부를 공개하면 안 되는 경우에는 정책에 따라 404를 사용할 수 있습니다.
- **④ 오류 응답 JSON (확정)** P Join 내부 API의 오류 응답은 `{"error":{"code":"...","message":"...","requestId":"..."}}` 형태로 통일합니다. `requestId`는 선택 필드입니다. 성공 응답 형식은 미확정입니다.
- **⑥ 세션 만료 및 작성 중 데이터 (확정)** 비활동 만료 24시간·절대 만료 7일을 기존 정책으로 유지하고, 자동 Polling은 비활동 시간을 갱신하지 않습니다. 인증이 필요한 저장 요청에 401이 오면 프론트엔드는 **작성 중인 입력값을 보존하고 재로그인을 안내**합니다. 재로그인 후 최신 데이터·권한을 확인하고 **사용자가 다시 저장**하도록 하며, 변경 요청을 무조건 자동 재전송하지 않습니다. 화면 이동·새로고침을 넘는 초안 보존 방법은 프론트엔드 구현에서 별도로 정합니다.

**공통 오류 응답 예시**

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "접근 권한이 없습니다.",
    "requestId": "req_123"
  }
}
```

<a id="endpoint-list"></a>

- 로그인 ID·이메일·닉네임은 가입·로그인·프로필 수정에서 해당하는 입력값의 앞뒤 공백을 제거한다. 닉네임 단어 사이 공백, 소개글의 의미 있는 줄바꿈은 유지한다. 비밀번호는 공백을 포함한 입력 원문 그대로 검증·해싱하고 가입·로그인·변경에 동일한 규칙을 적용한다.<br>MVP에서는 계정별·IP별 로그인 실패 횟수에 따른 잠금이나 차단을 구현하지 않는다. 로그인 실패 원인은 계정 존재 여부와 무관하게 동일한 오류 메시지로 반환한다. 이 선택은 비밀번호 추측 공격 위험이 남는다는 것을 전제로 한다.
- PostgreSQL 세션 저장소 조회·저장이 일시적으로 실패하면 **`503 SERVICE_UNAVAILABLE`**을 반환한다. 장애를 비로그인으로 오인해 `401`을 보내거나 클라이언트가 모든 쿠키를 지우도록 만들지 않는다. 요청을 안전하게 재시도할 수 있도록 장애를 기록한다.
- 가급적 같은 출처의 `/api` 프록시 또는 같은 Site의 서브도메인 구조를 선택한다. 프론트와 API가 분리된 출처라면 프론트 요청에 `credentials: "include"`를 적용하고 서버에서 정확한 Origin에만 Credential CORS를 허용한다. 완전히 다른 Site 사이에서는 브라우저의 서드파티 쿠키 제한을 고려하여 쿠키만으로 안정적 인증을 전제하지 않는다.
- 동일 사이트 배포가 가능한 경우 세션 쿠키의 기본값은 **`SameSite=Lax`**다. 로컬·미리보기·운영에서 실제 도메인 관계를 검증한다. 서로 다른 Site에서 쿠키 기반 `fetch`를 꼭 써야 한다면 `SameSite=None; Secure`가 필요할 수 있으나 서드파티 쿠키 차단 문제를 별도로 해결해야 한다.
- 세션 쿠키는 `Domain`을 지정하지 않는 Host-only 쿠키, `Path=/`로 발급한다. 불필요하게 모든 서브도메인으로 쿠키 범위를 넓히지 않는다. 앱이 리버스 프록시를 사용하면 최종 요청 호스트 기준으로 검증한다.
- HTTPS를 사용하는 미리보기·운영 환경은 **`Secure=true`**로 설정한다. HTTP 로컬 개발 환경에서만 `Secure=false`를 허용한다. 프록시 뒤 HTTPS 종료 환경에서는 서버가 요청의 보안 상태를 올바르게 인식하도록 신뢰 프록시 설정을 검증한다.
- 각 환경에서 실제 사용하는 **정확한 프론트 Origin(프로토콜·호스트·포트)**만 허용한다. 운영 Origin과 미리보기 Origin을 구분하며 Credential CORS에 와일드카드(`*`)를 사용하지 않는다. 승인되지 않은 Origin의 상태 변경 요청은 거부한다.
- CSRF 토큰은 회원가입·로그인·로그아웃 및 기타 상태 변경 요청에서 검사한다. 프로필 수정, 비밀번호 변경, 알림 읽음·삭제도 포함한다. 조회용 안전한 GET과는 구분한다.
- 프론트는 **`GET /api/auth/csrf-token`**으로 토큰을 요청하고, 상태 변경 API 호출 시 `X-CSRF-Token` 헤더로 전송한다. 토큰은 사용자 세션 또는 서버의 검증 정보에 결합되며, 인증 실패·세션 갱신 후에는 새 토큰을 사용하도록 처리한다.

### 이미지 업로드 계약

프로필 이미지와 프로젝트 대표 이미지는 아래 공통 계약을 사용합니다.

- **업로드 경로** 인증된 API 서버가 `multipart/form-data`의 `image` 필드를 받습니다. 객체 저장소 직접 업로드는 사용하지 않으며 상태 변경 요청에는 공통 CSRF 토큰·Origin 검증을 적용합니다.
- **허용 파일** JPEG·PNG, 5MB 이하, 가로·세로 각각 4096px 이하만 허용합니다. 빈 파일, GIF, SVG와 디코딩할 수 없는 이미지는 거부합니다.
- **검증·변환** 확장자와 클라이언트가 보낸 MIME을 신뢰하지 않고 파일 시그니처와 디코딩 가능 여부를 확인합니다. 검증 후 EXIF 등 메타데이터를 제거한 WebP로 재인코딩하며 원본은 보관하지 않습니다.
- **객체 키** 원본 파일명은 사용하지 않습니다. 서버가 UUID를 생성해 프로필은 `users/{userId}/avatars/{uuid}.webp`, 프로젝트는 `projects/{projectId}/covers/{uuid}.webp`로 저장합니다.
- **DB·응답** DB에는 객체 키만 저장합니다. `avatarUrl`과 `coverImageUrl`은 저장된 키로부터 생성한 지속 접근 가능한 공개 URL이며 업로드 객체가 없으면 `null`입니다.
- **교체 순서** 권한과 일반 입력값 검증 → 신규 이미지 검증·재인코딩 → 신규 객체 저장 → DB 객체 키 변경 → 기존 객체 삭제 순서로 처리합니다. DB 변경이 실패하면 신규 객체를 삭제하고 기존 이미지와 DB 값을 유지합니다.
- **삭제 실패** DB 변경 성공 뒤 기존 객체 삭제가 실패해도 요청은 성공으로 처리합니다. 실패한 객체 키를 기록해 재시도하며 프로젝트 하드 딜리트와 회원 개인정보 파기에도 같은 원칙을 적용합니다.
- **오류** 잘못되거나 손상된 파일은 `400 INVALID_FILE`, 제한 초과는 `413 FILE_TOO_LARGE`, 객체 저장소의 일시 장애는 `503 STORAGE_UNAVAILABLE`을 사용합니다. 인증·권한 오류는 공통 `401 UNAUTHENTICATED`·`403 FORBIDDEN` 계약을 따릅니다.

- 공개 프로젝트 데이터만 공유 캐시 후보로 두고, 개인 상태가 합쳐진 최종 응답은 Cache-Control: private, no-store로 반환한다.

## API 목록

카탈로그의 메서드와 경로를 그대로 표기합니다. 외부 API는 대상 호스트를 함께 표시합니다.

- [인증·사용자](#api-group-1)
- [프로젝트](#api-group-2)
- [지원·멤버](#api-group-3)
- [알림](#api-group-4)
- [대시보드·활동](#api-group-5)
- [프로젝트 1:1 채팅](#api-group-6)

<a id="api-group-1"></a>

### 인증·사용자

인증이 필요한 API에는 활성 계정만 접근할 수 있습니다. 탈퇴 계정은 기존 세션으로 개인 목록을 포함한 인증 필요 API에 접근할 수 없으며, 해당 계정에 연결된 외부 계정의 권한도 사용할 수 없습니다.

#### `POST /api/auth/signup` · 회원가입

로그인 ID·이메일·닉네임으로 계정을 만듭니다.

- **권한** 비로그인
- **명세** 문서 제안
- **요청 본문** loginId, password, email, nickname
- **대표 성공 응답** 201 Created + HttpOnly 세션 쿠키
- **검증·동작** loginId: 소문자·숫자·밑줄 4–20자, password 8–128자, nickname 2–20자. 이메일은 형식·최대 320자·중복만 확인하며 소유권 인증은 하지 않습니다. Argon2id 해시. 가입 후 인증 세션을 생성합니다. 계정 생성 후 세션 저장만 실패하면 `503 SIGNUP_SESSION_FAILED`를 반환하며 로그인 화면으로 안내합니다. 400 INVALID_INPUT · 409 DUPLICATE_ACCOUNT.
- **오류 응답** `400` `INVALID_INPUT` · `409` `DUPLICATE_ACCOUNT` · `503` `SIGNUP_SESSION_FAILED`

- 이메일은 앞뒤 공백을 제거하고 대소문자 차이만 있는 주소를 중복으로 취급한다. 조회·중복 검사가 일관되도록 정규화한 비교 키 또는 그에 상응하는 DB 고유 제약을 적용한다. 원본 주소 표시가 필요한 경우 비교값과 분리할 수 있다.
- 닉네임은 대소문자 비구분으로 중복 검사한다. 닉네임을 2~20자로 제한하고 앞뒤 공백을 제거한 결과로 검증하며, DB에 동일 기준의 고유 제약을 둔다.
- 파라미터는 개발자 PC가 아닌 실제 운영 백엔드 서버를 기준으로 정한다. 초기값은 `memoryCost=19456 KiB`, `timeCost=2`, `parallelism=1`을 제안값으로 적용한다. 동시 로그인 상황에서 응답 시간과 메모리 사용량을 측정해 배포 서버에 맞게 조정한다.
- MVP에서는 별도 페퍼를 적용하지 않는다. Argon2id와 사용자별 Salt를 기본 보호 수단으로 사용한다. 페퍼는 DB 밖에 보관할 키의 생성·보관·회전 절차가 준비된 뒤 검토한다.

#### `POST /api/auth/login` · 로그인

loginId와 비밀번호로 세션을 시작합니다.

- **권한** 비로그인
- **명세** 문서 제안
- **요청 본문** loginId, password
- **대표 성공 응답** 200 OK + HttpOnly 세션 쿠키
- **검증·동작** 이메일 로그인은 지원하지 않습니다. 탈퇴 계정은 로그인할 수 없습니다. 성공 시 세션 ID를 재발급합니다. 15분 내 5회 실패 제한 및 IP 제한. 400 INVALID_INPUT · 401 INVALID_CREDENTIALS · 429 TOO_MANY_REQUESTS.
- **계약 메모** Users 명세는 loginId만 받습니다. 기획안 F01의 이메일 로그인은 별도 확인이 필요합니다. 성공 본문의 세부 필드는 인증 상태 응답을 참고한 예시입니다.
- **오류 응답** `400` `INVALID_INPUT` · `401` `INVALID_CREDENTIALS` · `429` `TOO_MANY_REQUESTS`

- 로그인 비밀번호 검증이 성공한 경우 저장된 해시가 최신 설정이 아니면 최신 Argon2id 설정으로 재해싱한다. 기존 해시와 일치하는 경우에만 DB를 갱신하는 조건부 업데이트로 동시 비밀번호 변경을 덮어쓰지 않는다. 재해싱 저장 실패 시 기존 해시는 보존하고 오류를 기록한다. 해시 파라미터 변경만으로 모든 세션을 종료하지 않는다.

#### `GET /api/auth/google` · Google 로그인 시작

Google OpenID Connect Authorization Code 흐름을 시작합니다.

- **권한** 비로그인·로그인 모두 가능
- **쿼리** `returnTo`: 로그인 후 돌아갈 P Join 내부 경로. 외부 URL과 인증 진입 경로는 `/dashboard`로 대체합니다.
- **대표 성공 응답** `302 Found`로 Google 인증 화면 이동
- **검증·동작** 요청 Origin에 정확히 대응하는 등록 콜백 URI를 선택합니다. 요청마다 `state`, `nonce`, PKCE verifier를 생성하고 state별 HttpOnly·SameSite=Lax 쿠키에 10분간 저장합니다. 여러 탭의 진행 상태는 서로 덮어쓰지 않습니다.
- **실패 동작** 설정 누락이나 등록되지 않은 Origin이면 `/login?reason=google-unavailable`로 이동합니다.

#### `GET /api/auth/google/callback` · Google 로그인 콜백

Google의 인증 응답을 검증하고 P Join 세션을 생성합니다.

- **권한** 비로그인·로그인 모두 가능
- **쿼리** 성공 시 `code`, `state`; 취소·거절 시 `error`, `state`
- **대표 성공 응답** `302 Found` + HttpOnly 세션 쿠키 + 새 CSRF 쿠키
- **검증·동작** state의 일치·10분 만료·일회성 쿠키 폐기, PKCE code 교환, ID token 서명·issuer·audience·authorized party·만료·nonce·검증된 이메일을 확인합니다. 사용자 식별에는 Google `sub`만 사용합니다. 동일 `sub`의 활성 연결은 기존 사용자로 로그인하고, 처음 보는 `sub`는 사용자와 외부 계정을 한 트랜잭션으로 생성합니다.
- **계정 정책** 같은 이메일의 기존 로컬 계정과 자동 연결하지 않습니다. 탈퇴 사용자 또는 `CONNECTED`가 아닌 외부 계정 연결은 로그인할 수 없습니다. 탈퇴 후 30일간 기존 연결을 유지하며, 개인정보 정리 작업에서 연결을 삭제한 뒤에는 같은 Google 계정으로 새 P Join 계정을 만들 수 있습니다.
- **오류 이동** 취소 `google-cancelled` · 잘못되거나 만료된 요청 `google-invalid` · 기존 이메일 충돌 `google-conflict` · 탈퇴 연결 `google-withdrawn` · 비활성 연결 `google-account-unavailable` · 외부/서버 장애 `google-failed`.
- **운영** 응답은 `Cache-Control: private, no-store`입니다. 서버 로그에는 단계와 오류 코드만 기록하고 authorization code, token, 이메일은 기록하지 않습니다.

#### `POST /api/auth/logout` · 로그아웃

현재 서버 세션을 무효화하고 쿠키를 제거합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **대표 성공 응답** 204 No Content
- **검증·동작** CSRF 토큰·Origin 검사. 500 INTERNAL_SERVER_ERROR.
- **오류 응답** `500` `INTERNAL_SERVER_ERROR`

- 로그아웃 시 현재 세션 레코드를 즉시 파기하고 브라우저의 인증 쿠키를 제거한다. 로그아웃한 세션 ID로 다시 요청해도 인증되지 않아야 한다.
- PostgreSQL 세션 저장소의 만료 레코드를 주기적으로 정리한다. 저장소가 제공하는 prune 작업 또는 지정된 정리 프로세스 하나에서 수행한다. 다중 인스턴스 환경에서 각 서버가 중복으로 과도하게 정리하지 않도록 한다.

#### `GET /api/auth/me` · 인증 상태 조회

현재 세션의 사용자 기본 정보를 반환합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **대표 성공 응답** 200 {id,loginId,nickname}
- **검증·동작** 비활동 24시간·절대 만료 7일. 자동 polling은 비활동 시간을 갱신하지 않습니다. 401 UNAUTHENTICATED.
- **오류 응답** `401` `UNAUTHENTICATED`

#### `GET /api/users/me` · 내 프로필 조회

비밀번호 해시를 제외한 본인 프로필을 반환합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **대표 성공 응답** 200 {id,loginId,email,nickname,bio,avatarUrl,websiteUrl,githubUrl,featuredRepositories,techStacks}
- **기술 스택** `techStacks`는 선택 순서의 `{ techStackId, name, officialLogoUrl }` 배열입니다. 선택이 없으면 빈 배열을 반환합니다.
- **검증·동작** 본인 프로필만 조회. 401 UNAUTHENTICATED.
- **오류 응답** `401` `UNAUTHENTICATED`

#### `GET /users/{userId}` · 사용자 공개 프로필

프로젝트 팀원 패널의 “프로필 보기” 링크에서 사용합니다.

- **권한** 공개 범위 정책 미정
- **명세** 문서 제안
- **관련 화면** S08, S10, S11 · F11, F13, F15
- **대표 성공 응답** 200 사용자 공개 프로필
- **검증·동작** S11 문서는 이 경로를 다른 파트의 프로필 API로 참조합니다. Users 명세에는 타인 프로필 조회 계약이 없으므로 공개 필드·인가·prefix를 추가로 확정해야 합니다.
- **계약 메모** 팀원 카드에서 접근하는 공개 프로필의 필드와 조회 권한은 검토안입니다.
- **오류 응답** `404` 프로필을 찾을 수 없음 · 초안

- 비로그인 방문자·일반 멤버·프로젝트 소유자에게는 기본적으로 닉네임·프로필 사진·자기소개·외부 웹사이트 링크·GitHub 프로필 링크·표시 가능한 대표 프로젝트를 공개한다. 이메일·로그인 ID·비밀번호 해시 등 인증 정보는 공개하지 않는다. 프로젝트 권한은 공개 프로필을 통해 자동 부여되지 않는다.
- 공개 프로필 API는 **명시적 허용 필드(화이트리스트)**로 응답을 구성한다. `users` 전체 행을 그대로 직렬화하지 않고, 이메일·로그인 ID·비밀번호 해시·계정 내부 상태 등은 반환하지 않는다.
- 팀원 카드에서 공개 정보를 가져올 때 회원 담당의 공개 프로필 조회 계약을 재사용한다. 독립 엔드포인트가 필요한 경우 `GET /api/users/:userId`를 후보로 사용하며, 응답에 공개 허용 필드만 포함한다. 실제 경로는 팀 공통 API 라우트에 맞춘다.

#### GitHub 계정 연결 및 대표 프로젝트

| 메서드와 경로 | 입력 및 성공 응답 |
| --- | --- |
| `GET /api/users/me/github` | 200 `{ data: { connected, connectionId, login, selections } }`. 각 선택에 `repositoryId`, `name`, `url`, `unavailable`, `verificationExpired`를 제공한다. |
| `POST /api/users/me/github/connect` | 200 `{ data: { authorizationUrl } }`. 콜백과 같은 웹 Origin에서 시작한다. |
| `GET /api/users/me/github/callback` | 한 번만 쓸 수 있는 세션 연계 state와 PKCE를 검증한다. `/account?github=connected\|cancelled\|conflict\|failed`로 303 이동한다. |
| `GET /api/users/me/github/repositories?page=1` | 200 `{ data: { repositories, nextPage } }`. 연결한 계정 소유의 공개 저장소를 fork 포함 페이지 단위로 조회한다. |
| `PUT /api/users/me/github/featured-repositories` | `{ repositoryIds: ["123", "456"] }`를 받아 저장 후 연결 상태와 선택을 반환한다. 배열 순서대로 최대 3개를 저장한다. 빈 배열은 카드 전체를 내린다. |
| `DELETE /api/users/me/github` | 연결 및 대표 프로젝트 선택을 삭제하고 204를 반환한다. |

- 계정 설정 API는 세션 인증을 사용하고 상태 변경 요청에 CSRF 및 Origin 검증을 적용한다. 연결을 시작할 수 없는 Origin은 403 `INVALID_ORIGIN`을 반환한다. 미연결 상태의 목록 조회와 저장은 409 `GITHUB_NOT_CONNECTED`를 반환한다. 잘못되거나 선택할 수 없는 저장소 ID, 중복 및 3개 초과는 400 `INVALID_INPUT`, 앞선 변경으로 선택 버전이 바뀐 저장은 409 `GITHUB_SELECTION_CONFLICT`를 반환한다. GitHub에 일시적으로 접근할 수 없으면 503 `SERVICE_UNAVAILABLE`을 반환한다.
- 콜백의 `cancelled`는 승인 취소, `conflict`는 계정 연결 충돌, `failed`는 state 만료나 GitHub 인증 실패 등 기타 오류를 뜻한다. 로그에는 내부 코드, 처리 단계와 허용 목록의 GitHub 오류 코드만 남긴다.
- 본인·공개 프로필과 공개 프로젝트 상세의 소유자 정보에 연결된 GitHub 프로필 URL을 `githubUrl`로 제공한다. 연결이 없으면 `null`이다.
- 본인·공개 프로필의 `featuredRepositories`와 공개 프로젝트 상세의 `owner.featuredRepositories`는 공개 상태가 확인된 카드를 순서대로 제공한다. 각 카드는 `name`, `url`, `description`, `language`를 포함하며 마지막 두 항목은 비어 있을 수 있다.
- 저장 시 검증 이후 6시간마다 공개 상태와 소유권을 확인한다. 일시적인 실패에서는 마지막 확인 후 24시간까지 카드를 표시하며, 확인이 성공하면 자동으로 복구한다. 삭제·비공개 전환·소유권 이전이 확인되면 카드를 숨기고, 다시 표시하려면 사용자가 재선택한다.

#### `PATCH /api/users/me` · 내 프로필 수정

허용된 프로필 필드만 변경합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **요청 본문** nickname?, bio?, websiteUrl?, techStackIds?
- **대표 성공 응답** 200 수정된 프로필
- **검증·동작** nickname 2–20자 고유, bio 최대 500자, websiteUrl은 HTTP(S). 다른 필드는 거부합니다.
- **기술 스택** `techStackIds`는 카탈로그에 있는 UUID를 중복 없이 최대 10개까지 받습니다. 배열 순서대로 기존 선택을 교체하며, 빈 배열은 전체 해제하고 필드를 생략하면 기존 선택을 유지합니다.
- **계약 메모** 수정 응답은 내 프로필 조회와 같은 형태로 예시를 구성했습니다. 프로필 필드의 null·초기화 규칙은 명세에서 확인이 필요합니다.
- **오류 응답** `400` `INVALID_INPUT` 또는 `INVALID_TECH_STACK` (`field: "techStackIds"`) · `401` `UNAUTHENTICATED` · `409` `DUPLICATE_NICKNAME`

- 외부 프로필 주소는 **`http://` 및 `https://`**만 허용한다. `javascript:`, `data:` 등 실행이나 임의 스킴으로 이어지는 값을 거부하고 저장 전 서버에서 URL 형식을 검증한다.

#### `POST /api/users/me/avatar` · 프로필 사진 등록·변경

공통 [이미지 업로드 계약](#이미지-업로드-계약)에 따라 이미지를 검사하고 저장합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **요청 본문** `multipart/form-data`, `image` (JPEG/PNG, ≤5MB, 각 변 ≤4096px)
- **대표 성공 응답** 200 {avatarUrl}
- **검증·동작** 실제 파일 시그니처·해상도 검증, 메타데이터 제거, WebP 재인코딩, UUID 객체 키 생성. 교체 실패 시 기존 이미지를 유지합니다.
- **오류 응답** `400` `INVALID_FILE` · `401` `UNAUTHENTICATED` · `413` `FILE_TOO_LARGE` · `503` `STORAGE_UNAVAILABLE`

#### `PATCH /api/users/me/password` · 비밀번호 변경

현재 비밀번호 확인 후 새 비밀번호로 갱신합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **요청 본문** currentPassword, newPassword
- **대표 성공 응답** 204 + 세션 쿠키 삭제
- **검증·동작** 8–128자, 기존 값과 달라야 함. authVersion 증가를 원자 처리해 모든 기존 세션 무효화. 400 INVALID_INPUT / INVALID_CURRENT_PASSWORD / SAME_PASSWORD.
- **계약 메모** 비밀번호 요청 필드명은 기존 통합안 표기를 사용합니다.
- **오류 응답** `400` `INVALID_INPUT · INVALID_CURRENT_PASSWORD · SAME_PASSWORD` · `401` `UNAUTHENTICATED`

#### 회원 탈퇴

- **권한** 로그인한 본인
- **관련 기능** F04
- **검증·동작** 진행 중인 프로젝트의 소유권·참여 관계가 정리된 경우에 탈퇴할 수 있습니다. 성공 시 상태를 `withdrawn`으로 변경하고 `withdrawn_at`을 기록하며, 해당 사용자의 기존 세션을 모두 무효화합니다.
- **사전 조회** `GET /api/auth/withdrawal` → 200 `{ data: { blockers } }`. 제한 항목은 프로젝트 `id`, `title`, `action`(`transfer` 또는 `leave`)을 반환합니다. 기준은 `lifecycle_status = active`입니다.
- **최종 요청** `POST /api/auth/withdrawal` (CSRF 필요) → 204. 제한이 있으면 409 `WITHDRAWAL_BLOCKED`와 최신 `data.blockers`를 반환합니다. 비로그인 요청은 401입니다.

<a id="api-group-2"></a>

### 프로젝트

#### `POST /api/projects` · 프로젝트 생성

프로젝트와 기술 스택 연결, 소유자 멤버십을 한 트랜잭션에서 생성합니다.

- **권한** 로그인과 CSRF 토큰 필요
- **요청 본문** JSON. `title`, `description`, `detailTitle?`, `detailDescription?`, `recruitmentTarget?`, `recruitmentEndAt?`, `techStackIds?`
- **대표 성공 응답** 201 `{ data: { id, … } }`. `data.id`는 생성된 프로젝트 ID입니다.
- **검증·동작** 제목 2~100자, 설명 10~5,000자, 기술 스택 ID 중복 없이 최대 10개입니다. 기술 연결을 선택 순서대로 저장합니다. 모집 마감일이 없으면 상시 모집입니다.
- **오류 응답** `400 INVALID_PROJECT_INPUT` · `400 INVALID_TECH_STACK` · `401 UNAUTHENTICATED` · `403 INVALID_CSRF_TOKEN`
- **반영 범위** 대표 이미지 입력을 제거한 앱 PR #146 기준입니다.

#### `GET /api/projects/me` · 내 프로젝트 목록

소유 프로젝트를 페이지 단위로 조회합니다. S09에서 사용할 프로젝트 기간과 협업 공간을 항목에 포함합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **쿼리** page=1, size=20 (max 100), sort=createdAt_desc, status?, projectId?
- **대표 성공 응답** 200 {items,page,size,total,totalPages}. 항목에 프로젝트 기간과 협업 공간을 포함합니다.
- **검증·동작** `projectId`가 유효하지만 본인 소유 목록에 일치하는 프로젝트가 없으면 `200`과 `items: []`를 반환합니다. 잘못된 조회 값은 `400 INVALID_PAGINATION`입니다.
- **오류 응답** `400` `INVALID_PAGINATION` · `401` `UNAUTHENTICATED`

#### `GET /api/projects/{projectId}/overview` · 내 프로젝트 개요

S08에서 프로젝트 기본 정보, 모집 정보, 기술 스택, 멤버 수, 협업 공간을 조회합니다.

- **권한** 로그인한 프로젝트 소유자 또는 현재 멤버
- **응답** 200 프로젝트 개요와 요청자의 `isOwner`를 반환합니다. `memberCount`는 소유자 멤버십을 포함한 현재 멤버십 행 수입니다. 협업 공간은 소유자와 현재 멤버에게만 공개합니다.
- **오류 응답** `400 INVALID_PROJECT_ID` · `401 UNAUTHENTICATED` · `403 FORBIDDEN` · `404 PROJECT_NOT_FOUND`
- **반영 범위** 앱 PR #146 기준입니다.

#### `GET /api/projects/{projectId}` · 공개 프로젝트 상세

프로젝트 내용, 모집 정보, 기술 스택, 공고주의 공개 정보와 전체 좋아요 수를 조회합니다. S02 프로필 모달에는 사용자 공개 프로필 조회를 사용합니다. S08은 프로젝트 개요 조회를, S09는 소유 프로젝트 조회를 사용합니다.

- **권한** 공개
- **명세** 문서 제안
- **관련 화면** S02 · F07–F09
- **대표 성공 응답** 200 프로젝트 + owner + likeCount + currentRecruitmentCount + recruitmentTarget
- **`currentRecruitmentCount` (`integer`)** 현재 프로젝트 멤버십에 등록된 활성 계정의 수입니다. 프로젝트 소유자와 탈퇴 계정은 집계에서 제외합니다. 해당 멤버가 없으면 `0`입니다.
- **`recruitmentTarget` (`integer | null`)** 저장된 모집 예정 인원입니다. 미설정은 `null`이며, 저장된 `0`은 그대로 반환합니다.
- **⑤ 소유자 공개 정보 (팀 합의 완료)** 응답의 `owner`는 `{ userId: UUID, nickname: string, avatarUrl: string | null }`을 포함합니다. 프로필 사진이 없으면 `avatarUrl: null`을 반환하며, 이메일·로그인 ID·비밀번호 해시 등 비공개 계정 정보는 포함하지 않습니다. 비로그인 사용자에게도 같은 공개 정보를 제공합니다.
- **검증·동작** 로그인 여부와 관계없이 같은 응답을 반환합니다. 스택은 displayOrder 오름차순. 400 INVALID_PROJECT_ID · 404 PROJECT_NOT_FOUND.
- **계약 메모** 로그인 여부와 관계없이 같은 공개 필드를 반환합니다. 좋아요·북마크·지원의 내 상태는 로그인한 경우 프로젝트별 내 상태 조회에서 가져옵니다.
- **오류 응답** `400` `INVALID_PROJECT_ID` · `404` `PROJECT_NOT_FOUND`

#### `PATCH /api/projects/{projectId}` · 프로젝트 수정

프로젝트 기술 선택을 해제하면 해당 연결 행을 물리 삭제하고 기술 카탈로그는 유지합니다.

소유자 프로젝트의 전달 필드만 수정하고 기술 연결도 반영합니다.

- **권한** 로그인한 소유자와 CSRF 토큰 필요
- **요청 본문** JSON으로 수정할 필드만 전달합니다. `recruitmentEndAt`, `projectStartAt`, `projectEndAt`, `recruitmentTarget`, `techStackIds`, `collaborationLinks`를 포함할 수 있습니다.
- **대표 성공 응답** 200 수정된 프로젝트
- **기간·협업 공간** 예정 마감일을 `null`로 저장하면 날짜에 따른 모집 마감일이 없습니다. 생략한 값은 유지합니다. 프로젝트 시작일은 종료일 이하여야 합니다. 협업 링크는 제목과 HTTP(S) 주소를 가진 `{title,url}`을 최대 4개 저장합니다. 빈 배열은 모두 제거합니다.
- **즉시 마감** `{ "closeRecruitment": true }`를 단독으로 보냅니다. 서버는 실제 마감 시각 `recruitmentClosedAt`을 기록하고 예정 마감일을 보존합니다. 이미 마감됐다면 기존 값을 반환합니다. 마감 이후에 모집 예정 인원을 변경하면 `409 RECRUITMENT_CLOSED`를 반환합니다.
- **오류 응답** `400 INVALID_PROJECT_INPUT` · `400 INVALID_TECH_STACK` · `400 INVALID_PROJECT_ID` · `401 UNAUTHENTICATED` · `403 FORBIDDEN` · `403 INVALID_CSRF_TOKEN` · `404 PROJECT_NOT_FOUND` · `409 RECRUITMENT_CLOSED`
- **반영 범위** 앱 PR #146 기준입니다.

#### `PATCH /api/projects/{projectId}/status` · 프로젝트 상태 변경

lifecycleStatus를 허용된 상태 전이로 변경합니다.

- **권한** 소유자
- **명세** 문서 제안
- **요청 본문** lifecycleStatus, version?
- **대표 성공 응답** 200 {projectId,lifecycleStatus,version?,updatedAt}
- **검증·동작** COMPLETED 등 종료 상태와 모집기간 기반 모집 상태는 별도 개념. 상태값·전이는 팀 합의 전 제안. 400 INVALID_STATUS · 409 INVALID_STATUS_TRANSITION.
- **계약 메모** 기획안 F09는 날짜에 따른 모집 상태와 완료·중단 상태를 구별합니다. 상태값과 전이 정책은 팀 검토 대상입니다.
- **오류 응답** `400` `INVALID_STATUS · INVALID_PROJECT_ID` · `401` `UNAUTHENTICATED` · `403` `FORBIDDEN` · `404` `PROJECT_NOT_FOUND` · `409` `INVALID_STATUS_TRANSITION`

#### `DELETE /api/projects/{projectId}` · 프로젝트 삭제

프로젝트와 [프로젝트에 종속된 데이터](07_erd.md#프로젝트-삭제)를 물리 삭제합니다. 사용자 외부 계정 연결은 유지합니다.

- **권한** 소유자
- **명세** 문서 제안
- **대표 성공 응답** 204 No Content
- **검증·동작** 지원자나 멤버가 있어도 삭제할 수 있습니다. 기존 알림은 만료 정책을 따르며 삭제된 프로젝트와 그 지원 내역으로 이동하는 링크는 비활성화합니다.
- **오류 응답** `400` `INVALID_PROJECT_ID` · `401` `UNAUTHENTICATED` · `403` `FORBIDDEN` · `404` `PROJECT_NOT_FOUND`

#### `GET /api/tech-stacks` · 기술 스택 검색

선택 가능한 공통 기술 마스터를 검색합니다.

- **권한** 공개
- **명세** 문서 제안
- **쿼리** search? (이름·searchKeywords)
- **대표 성공 응답** 200 {items:[{techStackId,name,searchKeywords,officialLogoUrl}]}
- **검증·동작** 이름순 정렬 제안. 분류 필드는 ERD에 없어 분류 필터 보류. isActive도 추가 제안. 400 INVALID_SEARCH_QUERY.
- **오류 응답** `400` `INVALID_SEARCH_QUERY`

#### `PUT /api/projects/{projectId}/bookmark` · 프로젝트 북마크 등록

내 북마크를 멱등하게 등록합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **대표 성공 응답** 201 최초 / 200 이미 등록 {isBookmarked:true}
- **검증·동작** (userId,projectId) 중복 방지; 재등록은 최초 저장 시각 보존. 400 INVALID_PROJECT_ID · 401 UNAUTHENTICATED · 404 PROJECT_NOT_FOUND.
- **계약 메모** 로그인 필수. 인증 수단과 전달 방식은 팀 공통 인증 명세를 따릅니다.
- **오류 응답** `400` `INVALID_PROJECT_ID` · `401` `UNAUTHENTICATED` · `404` `PROJECT_NOT_FOUND`

#### `DELETE /api/projects/{projectId}/bookmark` · 프로젝트 북마크 해제

내 북마크 연결 행을 물리 삭제합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **대표 성공 응답** 200 {isBookmarked:false}
- **검증·동작** 이미 해제된 경우도 성공. 400 INVALID_PROJECT_ID · 401 · 404.
- **계약 메모** 로그인 필수. 인증 수단과 전달 방식은 팀 공통 인증 명세를 따릅니다.
- **오류 응답** `400` `INVALID_PROJECT_ID` · `401` `UNAUTHENTICATED` · `404` `PROJECT_NOT_FOUND`

#### `GET /api/me/bookmarks` · 내 북마크 목록

북마크한 프로젝트를 최근 저장순으로 조회합니다.

- **권한** 로그인 필요
- **명세** 구현 반영
- **관련 화면** S06 · F14
- **쿼리** `limit=6` (1–50), `cursor` 선택
- **대표 성공 응답** `200` `{ data: [{ projectId, title, description, lifecycleStatus, recruitmentEndAt, bookmarkedAt }], meta: { nextCursor } }`
  - `projectId`는 프로젝트 ID, `title`은 제목, `description`은 프로젝트 소개입니다.
  - `lifecycleStatus`는 `active`, `completed`, `stopped` 중 하나입니다. `recruitmentEndAt`은 `YYYY-MM-DD` 형식의 모집 마감일 또는 `null`입니다.
  - `bookmarkedAt`은 북마크 등록 시각(ISO 8601)입니다. `meta.nextCursor`는 다음 페이지가 있으면 문자열이며, 마지막 페이지에서는 `null`입니다.
- **검증·동작** 북마크 등록 시각 내림차순으로 정렬하고 동률이면 `projectId` 내림차순으로 정렬합니다. 빈 목록은 `{ data: [], meta: { nextCursor: null } }`입니다. 400 INVALID_LIMIT / INVALID_CURSOR · 401.
- **계약 메모** 로그인 필수. 인증 수단과 전달 방식은 팀 공통 인증 명세를 따릅니다.
- **오류 응답** `400` `INVALID_LIMIT · INVALID_CURSOR` · `401` `UNAUTHENTICATED`

#### `PUT /api/projects/{projectId}/like` · 프로젝트 좋아요 등록

내 좋아요를 멱등하게 추가하고 전체 건수를 돌려줍니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **대표 성공 응답** 201 최초 / 200 중복 {isLiked:true,likeCount}
- **검증·동작** 복합 PK(userId,projectId)로 중복 집계 방지. 400 INVALID_PROJECT_ID · 401 · 404.
- **계약 메모** 로그인 필수. 인증 수단과 전달 방식은 팀 공통 인증 명세를 따릅니다.
- **오류 응답** `400` `INVALID_PROJECT_ID` · `401` `UNAUTHENTICATED` · `404` `PROJECT_NOT_FOUND`

#### `DELETE /api/projects/{projectId}/like` · 프로젝트 좋아요 취소

내 좋아요 연결 행을 물리 삭제하고 전체 건수를 반환합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **대표 성공 응답** 200 {isLiked:false,likeCount}
- **검증·동작** 이미 취소돼도 전체 수를 정확히 반환. 400 INVALID_PROJECT_ID · 401 · 404.
- **계약 메모** 로그인 필수. 인증 수단과 전달 방식은 팀 공통 인증 명세를 따릅니다.
- **오류 응답** `400` `INVALID_PROJECT_ID` · `401` `UNAUTHENTICATED` · `404` `PROJECT_NOT_FOUND`

#### `GET /api/projects` · 공개 프로젝트 목록

공개 공고를 검색하고 기술 스택·모집 상태별로 조회합니다.

- **권한** 공개
- **명세** 문서 제안 · 누락 보완
- **관련 화면** S01 · F06, F09
- **쿼리** q?, techStackIds?, recruitmentStatus? (모집 중·마감 필터), sort?, limit?, cursor?
- **검색어** `q`는 프로젝트명, 연결된 기술 스택의 대표 이름, 검색 별칭 중 하나라도 대소문자 구분 없이 부분 일치하면 반환합니다. 최신순과 좋아요순에 같은 매칭 기준을 적용합니다. `techStackIds`에 여러 기술을 지정하면 모두 포함해야 하며, 이 필터와 검색어·모집 상태 조건은 함께 적용합니다.
- **대표 성공 응답** 200 {items,nextCursor}
- **검증·동작** 완료·중단 프로젝트도 공개 목록에서 상태를 표시하며 신규 지원은 차단합니다. 스크롤 추가 조회는 직전 nextCursor를 사용합니다. 기본 정렬은 최신 생성순입니다.
- **계약 메모** 최신 생성순으로 조회하고 생성 시각이 같으면 projectId 내림차순으로 정렬합니다. 프로젝트 분야 필터는 저장 필드와 분류값을 확정한 뒤 적용합니다.
- **오류 응답** `400` `INVALID_QUERY · INVALID_CURSOR`

#### `GET /api/projects/{projectId}/me` · 프로젝트별 내 상태 조회

로그인한 사용자의 좋아요·북마크·지원 상태를 조회합니다.

- **권한** 로그인 필요
- **명세** 문서 제안 · 분리
- **관련 화면** S02 · F07, F08
- **대표 성공 응답** 200 {isLiked,isBookmarked,myApplication}
- **검증·동작** 지원 이력이 없으면 myApplication은 null입니다.
- **계약 메모** 현재 로그인 세션의 사용자 기준으로 조회합니다. 비로그인 화면은 공개 상세만 호출합니다.
- **오류 응답** `400` `INVALID_PROJECT_ID` · `401` `UNAUTHENTICATED` · `404` `PROJECT_NOT_FOUND`

#### `GET /api/me/projects` · 참여 중인 프로젝트 목록

사용자 대시보드와 내 프로젝트에서 본인의 프로젝트 멤버십을 조회합니다.

- **권한** 로그인 필요
- **명세** 문서 제안 · 누락 보완
- **관련 화면** S06 · F14, S08
- **쿼리** limit?, cursor?, includeOwned?
- **대표 성공 응답** 200 {items,nextCursor}
- **검증·동작** 기본값은 프로젝트 멤버십 기준입니다. 앱 PR #146의 S08은 `includeOwned=true`를 보내 멤버십 행이 없는 본인 소유 프로젝트도 조회합니다. 소유권과 멤버십이 모두 있는 프로젝트는 한 번만 표시합니다.
- **계약 메모** 현재 사용자의 프로젝트 멤버십을 기준으로 조회합니다. 참여 시각 내림차순이며, 같은 시각에는 projectId 내림차순으로 정렬합니다. 멤버십 행이 없는 소유 프로젝트는 생성 시각을 참여 시각 대신 사용합니다.
- **S06 연동 검토** 카드에 필요한 프로젝트 ID·제목·소개·프로젝트 진행 상태·모집 마감일의 응답 필드와, 활성 멤버십·승인 지원 내역을 합칠 위치를 확정해야 합니다. 같은 프로젝트가 두 조건에 해당하면 화면에는 활성 멤버십 기준 카드 한 장을 표시합니다.
- **오류 응답** `400` `INVALID_LIMIT · INVALID_CURSOR` · `401` `UNAUTHENTICATED`

<a id="api-group-3"></a>

### 지원·멤버

#### `POST /api/projects/{projectId}/applications` · 프로젝트 지원

ERD의 applications 행을 생성합니다.

- **권한** 로그인 필요
- **명세** ERD 초안
- **관련 화면** S02 · M12 · F08
- **요청 본문** comment, privacyConsentAt
- **대표 성공 응답** 201 Application
- **검증·동작** ERD에 정의된 필드 기반 초안. 지원 가능 상태, 중복 지원 UNIQUE 제약, 동의 시각 검증은 팀 결정. 원문 ERD 기반 추론.
- **계약 메모** 기존 카탈로그의 privacyConsentAt을 유지했습니다. 체크박스의 동의 확인과 서버의 기록 시각을 어떤 값으로 교환할지는 확인이 필요합니다.
- **오류 응답** `400` 코멘트 또는 동의 입력 오류 · `401` 로그인 필요 · `404` `PROJECT_NOT_FOUND` · `409` 중복 지원 또는 지원할 수 없는 모집 상태

#### `GET /api/projects/{projectId}/applications` · 프로젝트 지원자 목록

프로젝트의 대기 지원자, 현재 승인 멤버, 거절·강퇴 이력을 조회합니다.

- **권한** 프로젝트 OWNER
- **명세** ERD 초안
- **관련 화면** S10 · F13
- **쿼리** q? (닉네임), status?, page=1, size=20
- **대표 성공 응답** 200 {items,total,page,size}
- **검증·동작** 닉네임 검색은 모든 상태에 적용합니다. 현재 승인 멤버를 페이지 분할 전에 우선 정렬합니다. 현재 멤버 여부와 강퇴 이력을 지원 승인·거절 상태와 구별할 수 있어야 합니다.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `PROJECT_NOT_FOUND`

#### `GET /api/me/applications` · 내 지원 내역

로그인 사용자의 프로젝트 지원을 조회합니다.

- **권한** 로그인 필요
- **명세** ERD 초안
- **관련 화면** S06 · F08, F14
- **쿼리** status?, page=1, size=20
- **대표 성공 응답** 200 {items,total,page,size}
- **검증·동작** applicantId는 세션 사용자로 제한. 해당 조회 경로는 ERD만으로 도출한 제안.
- **S06 연동 검토** 지원 상태와 취소 대상 지원 ID, 카드에 필요한 프로젝트 ID·제목·소개·프로젝트 진행 상태·모집 마감일의 응답 필드를 확정해야 합니다. 대기·거절·취소 상태를 포함해 페이지를 조회할 조건도 확정해야 합니다. 페이지 크기 기본값은 현 제안을 유지하며, S06은 6개씩 요청합니다.
- **오류 응답** `401` 로그인 필요

#### `GET /api/projects/{projectId}/applications/{applicationId}` · 지원 상세

지원 내용과 처리 상태를 조회합니다.

- **권한** 지원자 본인 또는 프로젝트 OWNER
- **명세** ERD 초안
- **관련 화면** S06, S10 · F08, F13
- **대표 성공 응답** 200 Application
- **검증·동작** 다른 사용자 지원의 비공개 comment 노출 방지. 404 APPLICATION_NOT_FOUND.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `APPLICATION_NOT_FOUND` 지원을 찾을 수 없음

#### `GET /api/projects/{projectId}/members` · 프로젝트 멤버 목록

project_members와 users를 조인해 팀원을 조회합니다.

- **권한** 프로젝트 소유자 또는 현재 멤버
- **명세** ERD 초안
- **관련 화면** S08, S11, S12 · F15, F16
- **쿼리** page=1, size=20 (max 100)
- **대표 성공 응답** 200 {items:[{userId,nickname,profileImageUrl,role,joinedAt}],page,size,total,totalPages}
- **검증·동작** 소유자 ID와 멤버 ID를 비교해 역할을 `OWNER` 또는 `MEMBER`로 반환합니다. 이메일·로그인 ID는 응답에 포함하지 않습니다. 앱 PR #146 기준입니다.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `PROJECT_NOT_FOUND`

#### `GET /api/projects/{projectId}/members/{userId}` · 프로젝트 멤버 상세

프로젝트 내 멤버 역할과 가입 정보를 조회하며, 대시보드에서 필요하면 최근 활동을 함께 조회합니다.

- **권한** 프로젝트 멤버
- **명세** ERD 초안
- **관련 화면** S11, S12 · F15, F16
- **쿼리** include=latestActivity?
- **대표 성공 응답** 200 {projectId,userId,role,joinedAt,user,latestActivity?}
- **검증·동작** 멤버십과 프로젝트 접근 검증. 개인정보는 사용자 프로필 공개 범위 따름.
- **계약 메모** include=latestActivity로 대시보드 모달용 팀원 정보를 조회합니다. P Join 활동이 없으면 latestActivity는 null이고, 직무·상태·연락처 표시는 검토안입니다.
- **오류 응답** `400` 지원하지 않는 include 값 · `401` 로그인 필요 · `403` 접근 권한 없음 · `404` 프로젝트 멤버를 찾을 수 없음

#### `PATCH /api/projects/{projectId}/members/{userId}` · 멤버 역할 변경

OWNER가 멤버의 role을 변경합니다.

- **권한** OWNER
- **명세** ERD 초안
- **관련 화면** S12 · F16
- **요청 본문** role
- **대표 성공 응답** 200 ProjectMember
- **검증·동작** ERD에는 role 컬럼만 있고 허용 역할과 변경 제약은 미정. 본인 권한 상승·마지막 OWNER 제거를 막는 정책 필요.
- **계약 메모** 변경 가능한 세부 역할은 검토 중입니다. 소유권 변경은 별도 소유권 이전 API의 계약을 따릅니다.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` 프로젝트 멤버를 찾을 수 없음

#### `DELETE /api/projects/{projectId}/members/{userId}` · 멤버 제거

팀 나가기와 강퇴 시 멤버십 행을 물리 삭제하고 지원 기록은 보존합니다. 현재 소유자의 멤버십은 소유권 이전 후에 삭제할 수 있습니다.

프로젝트에서 멤버십을 제거합니다.

- **권한** OWNER
- **명세** ERD 초안
- **관련 화면** S12 · F16
- **대표 성공 응답** 204 No Content
- **검증·동작** 프로젝트별 권한, OWNER 자신 제거·소유권 이전 정책 필요. 실제 API 미작성, ERD 기반 제안.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` 프로젝트 멤버를 찾을 수 없음 · `409` 소유자 또는 제거할 수 없는 멤버

#### `GET /api/projects/{projectId}/membership` · 멤버 설정 조회

- **권한** 프로젝트 소유자 또는 멤버
- **대표 성공 응답** 200 `{ data: { title, actorId, isOwner, candidates } }`. 소유자에게만 이전 가능한 활성 멤버의 `{ id, nickname }` 목록을 반환합니다. 응답에는 `Cache-Control: private, no-store`를 설정합니다.
- **오류 응답** `400` 프로젝트 ID 형식 오류 · `401` 로그인 필요 · `403` 접근 권한 없음 · `404` 프로젝트 없음

#### `DELETE /api/projects/{projectId}/members/me` · 프로젝트 나가기

- **권한** 프로젝트 멤버
- **관련 화면** S11, S12 · F15, F16
- **요청 본문** 없음
- **대표 성공 응답** 204 No Content
- **검증·동작** 본인의 멤버십 행을 물리 삭제하고 기존 지원 기록은 보존합니다. 현재 소유자는 소유권을 이전한 뒤 나갈 수 있습니다.
- **오류 응답** `400` 프로젝트 ID 형식 오류 · `401` 로그인 필요 · `403` 접근 권한 없음 · `404` 프로젝트 없음 · `409 OWNERSHIP_TRANSFER_REQUIRED` 소유권 이전 필요

#### `PUT /api/projects/{projectId}/owner` · 프로젝트 소유권 이전

- **권한** 현재 소유자
- **관련 화면** S11, S12 · F15, F16
- **요청 본문** `{ "newOwnerId": "<활성 프로젝트 멤버의 UUID>" }`
- **대표 성공 응답** 200 `{ data: Project }`. `data.ownerId`는 새 소유자의 ID입니다.
- **검증·동작** 프로젝트의 소유자 ID를 바꾸고 기존 소유자의 멤버십을 유지하거나 생성합니다. 두 변경은 한 트랜잭션으로 처리합니다.
- **오류 응답** `400` 프로젝트 ID 또는 요청 형식 오류 · `401` 로그인 필요 · `403` 소유권 이전 권한 없음 · `404` 프로젝트 또는 이전 대상 멤버 없음 · `409 ALREADY_PROJECT_OWNER` 현재 소유자에게 이전 요청

#### `POST /api/projects/{projectId}/applications/bulk-reject` · 지원 일괄 거절

확인한 지원 건 중 아직 대기 중인 건을 거절합니다.

- **권한** 프로젝트 소유자
- **명세** ERD 초안 · 누락 보완
- **관련 화면** S10 · M04 · F13
- **요청 본문** applicationIds
- **대표 성공 응답** 200 {rejectedCount,skippedApplicationIds}
- **검증·동작** 모달에서 확인한 ID만 대상으로 합니다. 다른 프로젝트의 지원은 포함할 수 없습니다.
- **계약 메모** 모달 확인 뒤 새로 접수된 지원은 대상에 포함하지 않습니다. 확인한 대상 중 아직 대기 중인 지원만 거절하고, 처리된 대상은 응답에 별도로 표시합니다.
- **오류 응답** `400` 지원 ID 목록이 비어 있거나 형식이 올바르지 않음 · `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `APPLICATION_NOT_FOUND` 지원을 찾을 수 없음

#### `PATCH /api/projects/{projectId}/applications/{applicationId}/decision` · 지원 승인·거절

프로젝트 소유자가 대기 중인 지원을 승인하거나 거절합니다.

- **권한** 프로젝트 소유자
- **명세** ERD 초안 · 분리
- **관련 화면** S10 · F13
- **요청 본문** status: ACCEPTED 또는 REJECTED
- **대표 성공 응답** 200 Application
- **검증·동작** 승인 시 지원 상태 갱신과 멤버 등록을 같은 트랜잭션에서 처리합니다.
- **계약 메모** 승인 시 지원 상태 갱신과 멤버 등록을 한 트랜잭션에서 처리합니다.
- **오류 응답** `400` 처리 상태가 올바르지 않음 · `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `APPLICATION_NOT_FOUND` 지원을 찾을 수 없음 · `409` 이미 처리되었거나 허용되지 않는 상태 전이 · 초안

#### `PATCH /api/projects/{projectId}/applications/{applicationId}/cancel` · 내 지원 취소

지원자 본인이 대기 중인 지원을 취소하면 지원 행을 유지하고 상태를 `cancelled`로 변경합니다.

- **권한** 지원자 본인
- **명세** ERD 초안 · 분리
- **관련 화면** S02, S06 · F08
- **대표 성공 응답** 200 Application
- **검증·동작** 요청을 실행한 사용자의 본인 지원과 대기 상태를 확인합니다.
- **계약 메모** 지원자 본인의 대기 중 지원만 취소할 수 있습니다.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `APPLICATION_NOT_FOUND` 지원을 찾을 수 없음 · `409` 이미 처리되었거나 허용되지 않는 상태 전이 · 초안

<a id="api-group-4"></a>

### 알림

#### `GET /api/notifications` · 알림 목록

만료되지 않은 내 알림을 최신순으로 조회합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **관련 화면** S15 · F20
- **쿼리** page=1, limit=20, filter=all|unread
- **대표 성공 응답** 200 {items,page,limit,total}
- **검증·동작** Polling 30–60초. 자동 조회는 세션 비활동 타이머를 갱신하지 않습니다. 400 INVALID_QUERY · 401 UNAUTHENTICATED.
- **오류 응답** `400` `INVALID_QUERY` · `401` `UNAUTHENTICATED`

#### `GET /api/notifications/unread-count` · 미확인 알림 수

만료되지 않은 내 readAt=null 알림 수를 반환합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **관련 화면** S15 · F20
- **대표 성공 응답** 200 {count:number}
- **검증·동작** 자동 polling은 세션 활동 시각 갱신에서 제외. 401 UNAUTHENTICATED.
- **오류 응답** `401` `UNAUTHENTICATED`

#### `PATCH /api/notifications/{id}/read` · 알림 읽음 처리

읽지 않은 내 알림에 readAt을 기록합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **관련 화면** S15 · F20
- **대표 성공 응답** 200 {id,readAt,...}
- **검증·동작** 반복 요청에도 최초 readAt 유지, 소유자 검사. 401 · 404 NOT_FOUND.
- **계약 메모** 원문 예시가 명시한 id·readAt을 표시했습니다. 그 외 응답 필드는 원문에서 생략되어 있습니다.
- **오류 응답** `401` `UNAUTHENTICATED` · `404` `NOT_FOUND`

#### `PATCH /api/notifications/read-all` · 알림 전체 읽음

내 미확인 알림을 조건부 일괄 갱신합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **관련 화면** S15 · F20
- **대표 성공 응답** 200 {updatedCount:number}
- **검증·동작** userId와 readAt=null 조건으로 updateMany. 401 UNAUTHENTICATED.
- **오류 응답** `401` `UNAUTHENTICATED`

#### `DELETE /api/notifications/{id}` · 읽은 알림 삭제

읽은 본인 알림만 삭제합니다.

- **권한** 로그인 필요
- **명세** 문서 제안
- **관련 화면** S15 · F20
- **대표 성공 응답** 204 No Content
- **검증·동작** 미확인 알림 삭제는 거부. 400 NOT_READ · 401 · 404 NOT_FOUND. 알림은 30일 후 정기 삭제 제안.
- **오류 응답** `400` `NOT_READ` 미확인 알림 삭제 불가 · `401` `UNAUTHENTICATED` · `404` `NOT_FOUND`

<a id="api-group-5"></a>

- 지원 접수와 지원 취소는 해당 프로젝트 소유자에게, 지원 승인과 거절은 해당 지원자에게 알림을 생성한다. 이벤트를 실행한 본인에게 동일 이벤트 알림을 중복 발송하지 않는다. 실제 지원 상태 변경이 성공한 뒤 해당 이벤트를 발생시킨다.
- 지원 접수: `{닉네임}님이 {프로젝트명}에 지원했습니다.` / 승인: `{프로젝트명} 지원이 승인되었습니다.` / 거절: `{프로젝트명} 지원이 거절되었습니다.` / 취소: `{닉네임}님이 {프로젝트명} 지원을 취소했습니다.`. 사용자·프로젝트 명칭은 알림 생성 시점의 표시용 값으로 처리한다.
- `targetUrl`은 P-Join 내부 허용 경로로 제한한다. 지원자 관리, 내 지원 내역, 프로젝트 상세, 알림 센터 등 실제 앱 라우터에 정의된 경로만 생성한다. 후보 경로는 `/projects/:projectId/applications`, `/me/applications`, `/projects/:projectId`, `/notifications`이며 라우터에 맞춰 계약한다. 외부 URL과 개방형 리다이렉트는 허용하지 않는다.
- 일괄 거절 등에서 실제로 상태가 변경된 지원 건마다 한 번만 알림을 만든다. 동일 요청이 재시도되거나 이미 처리된 지원을 다시 건드릴 경우 새 알림을 중복 생성하지 않는다. 상태 변경과 이벤트 생성의 일관성을 확보하고 실패를 안전하게 재시도할 수 있도록 한다.
- 만료 레코드를 삭제하는 배치 작업을 **매일 03:00(KST)**에 실행한다. 해당 시각 이전에도 조회 API에서는 만료 항목이 보이지 않도록 한다. 대량 삭제가 한 번에 몰리면 일정 건수씩 나누어 처리할 수 있다.

### 대시보드·활동

#### `GET /projects/{projectId}/dashboard` · 프로젝트 대시보드

프로젝트·주간 목표·P Join 최근 활동·멤버을 묶어 반환합니다.

- **권한** OWNER, MEMBER
- **명세** 문서 제안
- **관련 화면** S11 · F15
- **대표 성공 응답** 200 {project,weeklyGoal,latestActivity,members,meta}
- **검증·동작** 캐시 TTL 60초 제안, 변경 이벤트에 무효화. 원문 경로 prefix 없음.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `PROJECT_NOT_FOUND`

#### `GET /projects/{projectId}/activities` · 최근 활동 목록

P Join에서 발생한 지원 상태·목표 관련 활동을 최신순 커서로 조회합니다.

- **권한** OWNER, MEMBER
- **명세** 문서 제안
- **관련 화면** S11 · F15
- **쿼리** limit=10 (max 50), cursor?, type?
- **대표 성공 응답** 200 {items,nextCursor}
- **검증·동작** 지원 활동의 노출 항목·열람 범위와 활동 유형 값은 미정입니다.
- **오류 응답** `401` 로그인 필요 · `403` 접근 권한 없음 · `404` `PROJECT_NOT_FOUND`

<a id="api-group-6"></a>

### 프로젝트 1:1 채팅

S02에서는 기존 지원 건별 1:1 채팅을 사용합니다. S08·S10에서는 프로젝트 공고주가 다른 현재 멤버와 1:1 채팅할 수 있습니다. API 경로, 요청·응답, 참여자 변경, 상태별 권한, 읽음·알림, 갱신과 보존 정책은 상세 설계에서 확정합니다.

<a id="replaced-endpoints"></a>

## 대체된 API

| 이전 계약 | 현재 제안 |
| --- | --- |
| `PATCH /api/projects/{projectId}/applications/{applicationId}/status` | `PATCH /api/projects/{projectId}/applications/{applicationId}/decision`<br>`PATCH /api/projects/{projectId}/applications/{applicationId}/cancel` |
| `GET /projects/{projectId}/members/{userId}/summary` | `GET /api/projects/{projectId}/members/{userId}` |

<a id="schema-review"></a>

## ERD 검토

기존 구조는 [07_erd.md](07_erd.md)를 참고합니다. 아래에는 카탈로그에서 검토 중인 모델을 정리합니다.

- **project_tech_stacks** 프로젝트와 기술 카탈로그 사이의 다대다 연결입니다. `(projectId, techStackId)` 복합 PK와 `displayOrder`를 사용합니다. API의 `techStackIds`는 이 관계에 행으로 저장합니다.
- **applications** 기존 필드: `applicationId`, `projectId`, `applicantId`, `comment`, `privacyConsentAt`, `status`, `handledByUserId`, `handledAt`, 생성·수정 시각.
- **project_members** 복합 PK `(projectId, userId)`, `role`, `joinedAt`. 팀 나가기·강퇴 시 멤버십 삭제와 지원 기록 보존, 현재 소유자의 멤버십 삭제 전 소유권 이전은 [ERD의 개별 삭제와 상태 변경](07_erd.md#개별-삭제와-상태-변경)을 따릅니다.

<a id="open-decisions"></a>

## 팀 합의 항목

- **인증·오류 규칙 (합의 완료, 세부 명세 동기화 필요)** P Join 내부 보호 API의 HttpOnly 세션 쿠키, 상태 변경 시 CSRF·Origin 검증, 401 `UNAUTHENTICATED` / 403 `FORBIDDEN`, 오류 JSON `{error:{code,message,requestId?}}`로 확정했습니다. 카탈로그와 도메인별 기존 예시에 남은 Bearer·평면 오류·기타 오류 봉투 표현은 수정해야 합니다. **성공 응답 JSON 형식** 통일은 별도 미확정 항목입니다.
- **경로 버전 및 회원관리** `/api`와 루트 상대 경로가 혼재합니다. Applications·Members의 세부 API는 ERD 기반 초안으로 제안했으며 상태값·역할·승인 권한이 필요합니다.
- **Projects 스키마·상태** `version`, 상태 전이 및 모집 기간과 lifecycleStatus 관계는 추가 제안입니다. 모집 상태를 종료 상태와 분리할지 합의가 필요합니다.
- **ERD와 API 필드 매핑** Users API의 `avatarUrl`은 ERD의 `profile_image_key`, Projects API의 `coverImageUrl`은 `cover_image_key`로 만든 공개 URL입니다. `websiteUrl`과 `portfolio_url`의 매핑은 동일한 프로필 링크를 가리킵니다. Notifications API의 `message`·`targetUrl`은 알림 생성 시 저장한 값입니다.
- **ERD 관계와 보존 정책** 승인 인원·자격, applications 중복 지원 제약, 멤버/owner 전환 및 연관 데이터 삭제를 확정해야 합니다.
- **REST·GraphQL 및 캐시** REST를 기본으로 하고 GraphQL은 측정된 병목에서만 검토합니다. ETag/If-None-Match와 304, `Retry-After` 우선·제한된 지수 backoff를 적용합니다.
- **응답 필드·삭제·만료 정책** Notifications API의 읽음 전용 삭제와 30일 만료, Schedules 물리 삭제 규칙을 실제 FK/운영 정책과 맞춰야 합니다.
