# P Join · 기술 스택 카탈로그

S07 프로젝트 생성과 S09 프로젝트 설정에서 사용자가 검색하고 선택할 수 있는 기술 스택의 초기 목록 제안입니다. 팀 개발 환경에서 사용하는 기술과 버전은 [개발 환경 문서](06_tech_stack.md)에 있습니다.

## 초기 목록 후보

| 분야 | 핵심 기술 스택 | 주요 특징 및 용도 |
| --- | --- | --- |
| 프로그래밍 언어 | C, C++, C#, Java, Python, JavaScript, TypeScript, Go, Rust, Swift, Kotlin | 시스템 개발(C/C++/Rust), 백엔드 및 범용(Java/Python/Go), 웹(JS/TS), 모바일 앱(Swift/Kotlin) |
| 프론트엔드 (웹) | React, Vue.js, Angular, Next.js, Tailwind CSS, Vite | UI 구축(React/Vue/Angular), 풀스택 프레임워크(Next.js), 스타일링(Tailwind), 빌드 도구(Vite) |
| 백엔드 (서버) | Node.js, Express, NestJS, Spring Boot, Django, FastAPI, ASP.NET Core, Gin | 서버 런타임(Node.js), 서버 프레임워크(Express/NestJS/Spring Boot/Django/ASP.NET Core), API 개발(FastAPI/Gin) |
| 모바일 및 게임 | Flutter, React Native, SwiftUI, Jetpack Compose, Unity, Unreal Engine | 크로스플랫폼 앱(Flutter/React Native), 네이티브 UI(SwiftUI/Jetpack Compose), 게임 엔진(Unity/Unreal Engine) |
| 데이터베이스 | MySQL, PostgreSQL, Oracle, MongoDB, Redis, Elasticsearch, Firebase | 관계형 DB(MySQL/PostgreSQL/Oracle), 문서 DB(MongoDB), 인메모리 캐시(Redis), 검색(Elasticsearch), 앱 백엔드 서비스(Firebase) |
| 인프라 및 클라우드 | Docker, Kubernetes, AWS, GCP, Azure, Terraform, GitHub Actions, Nginx, Linux | 컨테이너·오케스트레이션(Docker/Kubernetes), 클라우드(AWS/GCP/Azure), 인프라 관리(Terraform), 배포 자동화(GitHub Actions), 웹 서버(Nginx), 운영체제(Linux) |
| AI 및 데이터 | PyTorch, TensorFlow, Pandas, NumPy, Apache Spark, Hugging Face, LangChain | 딥러닝(PyTorch/TensorFlow), 데이터 분석(Pandas/NumPy), 분산 데이터 처리(Spark), 모델 공유·활용(Hugging Face), LLM 응용(LangChain) |

분야는 초기 목록을 검토하기 위한 분류입니다. Node.js, Express, NestJS는 각각 독립적으로 선택할 수 있는 항목으로 제안합니다.

## 검색 및 선택 기준

- 기술 이름과 검색 키워드로 대소문자를 구분하지 않고 부분 검색합니다.
- 프로젝트와 내 프로필은 각각 카탈로그에 존재하는 기술을 중복 없이 최대 10개까지 선택할 수 있습니다. 내 프로필의 기술 스택은 선택 사항입니다.
- 데이터 모델과 검색 API는 [ERD](07_erd.md)와 [API 레퍼런스](08_api_reference.md)를 따릅니다.

## 초기 검색 별칭

초기 카탈로그를 등록할 때 아래 표의 값을 해당 기술의 `tech_stacks.search_keywords`에 하나의 문자열로 저장합니다. 별칭은 공백으로 구분합니다. 화면에는 `name`의 대표 이름을 표시하며, 표에 없는 기술은 별칭 없이 등록할 수 있습니다.

| 대표 이름 (`name`) | 저장할 검색 키워드 (`search_keywords`) |
| --- | --- |
| JavaScript | `JS 자바스크립트` |
| TypeScript | `TS 타입스크립트` |
| PostgreSQL | `Postgres 포스트그레스` |
| Kubernetes | `K8s 쿠버네티스` |

[기술 스택 스키마 이슈 #56](https://github.com/commit-us/p-join-app/issues/56)의 별칭 조회 완료 기준은 초기 카탈로그를 등록한 뒤 다음 요청을 각각 보내 확인합니다.

- `GET /api/tech-stacks?search=JS`의 `data.items`에 `name`이 `JavaScript`인 항목이 포함됩니다.
- `GET /api/tech-stacks?search=자바스크립트`(URL 인코딩 적용)의 `data.items`에도 같은 `techStackId`의 `JavaScript`가 포함됩니다.

## 운영 기준 제안

- 사용 조건을 확인한 로고만 등록합니다. 로고가 없으면 기술 이름을 표시합니다.

## 합의할 항목

- [ ] MVP 초기 목록과 추가·제외할 기술
- [ ] 공식 표시 이름, 검색 별칭, 로고 출처와 사용 조건
- [ ] 신규 기술 추가 요청 절차와 카탈로그 관리 담당자

관련 이슈는 [기술 스택 카탈로그 기준 검토 #40](https://github.com/commit-us/p-join-app/issues/40)입니다.
