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

초기 카탈로그 시드는 아래 별칭을 `tech_stacks.search_keywords`에 쉼표와 공백(`, `)으로 구분하여 등록합니다. `자바 스크립트`처럼 공백이 있는 표기도 별칭 하나로 저장합니다. 기존 공백 구분 키워드는 보존하고 누락된 별칭만 추가합니다. 화면에는 `name`의 대표 이름을 표시합니다.

| 대표 이름 (`name`) | 검색 별칭 (`search_keywords`) |
| --- | --- |
| C | `씨` |
| C++ | `씨플러스플러스, 씨 플러스 플러스` |
| C# | `씨샵, 씨샤프` |
| Java | `자바` |
| Python | `파이썬` |
| JavaScript | `JS, 자바스크립트, 자바 스크립트` |
| TypeScript | `TS, 타입스크립트, 타입 스크립트` |
| Go | `고, 고랭` |
| Rust | `러스트` |
| Swift | `스위프트` |
| Kotlin | `코틀린` |
| React | `리액트` |
| Vue.js | `뷰, 뷰제이에스, 뷰 제이에스` |
| Angular | `앵귤러` |
| Next.js | `넥스트, 넥스트제이에스, 넥스트 제이에스` |
| Tailwind CSS | `테일윈드, 테일윈드 씨에스에스` |
| Vite | `비트, 바이트` |
| Node.js | `노드, 노드제이에스, 노드 제이에스` |
| Express | `익스프레스` |
| NestJS | `네스트, 네스트제이에스, 네스트 제이에스` |
| Spring Boot | `스프링부트, 스프링 부트` |
| Django | `장고` |
| FastAPI | `패스트에이피아이, 패스트 에이피아이` |
| ASP.NET Core | `에이에스피닷넷 코어, 에이에스피 닷넷 코어` |
| Gin | `진` |
| Flutter | `플러터` |
| React Native | `리액트네이티브, 리액트 네이티브` |
| SwiftUI | `스위프트유아이, 스위프트 유아이` |
| Jetpack Compose | `젯팩컴포즈, 젯팩 컴포즈, 제트팩 컴포즈` |
| Unity | `유니티` |
| Unreal Engine | `언리얼엔진, 언리얼 엔진` |
| MySQL | `마이에스큐엘, 마이 에스큐엘, 마이시퀄` |
| PostgreSQL | `Postgres, 포스트그레스, 포스트그레에스큐엘, 포스트그레 에스큐엘` |
| Oracle | `오라클` |
| MongoDB | `몽고디비, 몽고 디비` |
| Redis | `레디스` |
| Elasticsearch | `엘라스틱서치, 엘라스틱 서치` |
| Firebase | `파이어베이스, 파이어 베이스` |
| Docker | `도커` |
| Kubernetes | `K8s, 쿠버네티스, 쿠버네테스` |
| AWS | `에이더블유에스, 아마존 웹 서비스` |
| GCP | `지씨피, 지시피, 구글 클라우드` |
| Azure | `애저, 아주르` |
| Terraform | `테라폼` |
| GitHub Actions | `깃허브액션, 깃허브 액션, 깃허브 액션스` |
| Nginx | `엔진엑스, 엔진 엑스` |
| Linux | `리눅스` |
| PyTorch | `파이토치, 파이 토치` |
| TensorFlow | `텐서플로, 텐서플로우, 텐서 플로우` |
| Pandas | `판다스, 팬더스` |
| NumPy | `넘파이, 넘피` |
| Apache Spark | `아파치스파크, 아파치 스파크` |
| Hugging Face | `허깅페이스, 허깅 페이스` |
| LangChain | `랭체인, 랭 체인` |

[기술 스택 스키마 이슈 #56](https://github.com/commit-us/p-join-app/issues/56)의 별칭 조회 완료 기준은 초기 카탈로그를 등록한 뒤 다음 요청을 각각 보내 확인합니다.

- `GET /api/tech-stacks?search=JS`의 `data.items`에 `name`이 `JavaScript`인 항목이 포함됩니다.
- `GET /api/tech-stacks?search=자바스크립트`(URL 인코딩 적용)의 `data.items`에도 같은 `techStackId`의 `JavaScript`가 포함됩니다. `자바 스크립트`로 검색해도 같은 항목이 반환됩니다.

## 운영 기준 제안

- 사용 조건을 확인한 로고만 등록합니다. 로고가 없으면 기술 이름을 표시합니다.

## 합의할 항목

- [ ] MVP 초기 목록과 추가·제외할 기술
- [ ] 공식 표시 이름, 검색 별칭, 로고 출처와 사용 조건
- [ ] 신규 기술 추가 요청 절차와 카탈로그 관리 담당자

관련 이슈는 [기술 스택 카탈로그 기준 검토 #40](https://github.com/commit-us/p-join-app/issues/40)입니다.
