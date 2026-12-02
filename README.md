# Coupley 💑

> 둘이 함께 쓰는 커플 공유 캘린더

연인이 하나의 캘린더를 함께 쓰는 Flutter 앱입니다. 한 사람이 일정을 추가하면 상대방 화면에 실시간으로 나타나고 푸시 알림도 갑니다. 개인 일정과 커플 일정을 한 화면에서 함께 보고, 사귄 날을 기준으로 기념일을 자동으로 챙겨 줍니다. 네트워크가 없어도 일정을 추가할 수 있고, 연결되면 자동으로 동기화됩니다.

<br>

## 📸 스크린샷

| 로그인 | 휴대폰 로그인 | 오늘 일정 | 달력 |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/2026-11-16/01_login.png" width="200"> | <img src="docs/screenshots/2026-11-16/02_phone_login.png" width="200"> | <img src="docs/screenshots/2026-11-16/03_today.png" width="200"> | <img src="docs/screenshots/2026-11-16/04_calendar.png" width="200"> |

| 일정 추가 | 기념일 | 커플 연결 | 설정 |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/2026-11-16/05_add_event.png" width="200"> | <img src="docs/screenshots/2026-11-16/06_anniversaries.png" width="200"> | <img src="docs/screenshots/2026-11-16/07_couple_connected.png" width="200"> | <img src="docs/screenshots/2026-11-16/08_settings.png" width="200"> |

<br>

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 🔐 로그인 | 휴대폰 번호(SMS 인증), 카카오, Google, Apple(iOS) |
| 💞 커플 연결 | 6자리 초대 코드를 만들어 카카오톡 등으로 공유하고, 상대가 입력하면 연결. 연결 해제 지원 |
| 🗂 하단 탭 | 오늘 일정 · 달력 · 기념일 · 설정 |
| 📅 일정 관리 | 추가·수정·삭제, 종일/시간 지정, 설명 입력 |
| 👤 개인 / 커플 구분 | 개인 일정과 커플 일정을 색상과 뱃지로 구분, 커플 일정에는 작성자("나" / 상대 닉네임) 표시 |
| 🔄 실시간 동기화 | 한쪽이 바꾼 커플 일정이 상대 화면에 즉시 반영 |
| 🔔 푸시 알림 | 커플 일정이 추가·수정·삭제되면 상대에게 FCM 알림 (설정에서 끄기 가능) |
| 💝 기념일 | 함께한 날 D+N, 100일 단위·N주년 자동 계산, 직접 기념일 추가 |
| 🇰🇷 한국형 캘린더 | 한글 요일, 주말·공휴일 색상 표시 |
| 📡 오프라인 지원 | 네트워크 없이도 일정 추가, 복구 시 자동 동기화 |
| ⚙️ 설정 | 닉네임 변경, 알림 설정, 개인정보처리방침, 로그아웃, 회원 탈퇴 |

<br>

## 🛠 기술 스택

**앱**
- Flutter (Dart), `flutter_riverpod` 2 — 상태 관리
- `go_router` — 선언적 라우팅, `StatefulShellRoute`로 하단 탭별 화면 상태 유지
- `drift` — 로컬 데이터베이스 (Firestore의 로컬 미러)
- `table_calendar`, `intl`, `share_plus`, `url_launcher`, `shared_preferences`

**백엔드 (Firebase)**
- `cloud_firestore` — 원격 데이터베이스 (진실의 원천)
- `firebase_auth` — 휴대폰 인증, Google, Apple, 카카오(Custom Token)
- `cloud_functions` — 카카오 로그인 토큰 발급, 회원 탈퇴, 푸시 알림 트리거
- `firebase_messaging`, `flutter_local_notifications` — 푸시 알림
- Firebase Hosting — 개인정보처리방침 페이지

**로그인 SDK**
- `kakao_flutter_sdk_user`, `google_sign_in`, `sign_in_with_apple`

**빌드·배포**
- Codemagic — iOS(TestFlight), Android(Play 내부 테스트) 스토어 빌드

<br>

## 🏗 아키텍처

### Feature-first

기능별로 폴더를 나누고(`auth`, `calendar`, `couple`, `settings`), 각 기능 안에서 모델·프로바이더·위젯을 분리했습니다. 여러 기능이 함께 쓰는 서비스와 디자인 요소는 `core/`에 모았습니다.

### 단방향 동기화: Firestore → Drift → 화면

**Firestore를 진실의 원천(source of truth), Drift를 로컬 미러**로 두었습니다.

```
[일정 추가/수정/삭제]
        │
        ▼
   Firestore  ◀── 모든 쓰기는 여기로만
        │
        ▼
   실시간 리스너 (snapshots)
        │
        ▼
   Drift (로컬 DB)  ──▶  화면(UI)
```

- 모든 변경은 **Firestore에만** 기록합니다.
- 화면에 보이는 데이터는 **Drift**에서 읽습니다.
- Firestore 실시간 리스너가 변경을 감지해 Drift에 반영합니다.
- "내가 추가한 일정"과 "상대가 추가한 일정"이 같은 경로로 들어오므로 처리 방식이 하나로 통일됩니다.

리스너는 범위별로 나눴습니다.
- **커플 일정 리스너** — `coupleId` 기준
- **개인 일정 리스너** — 본인의 `coupleId == null` 일정 기준

### 서버 로직 (Cloud Functions)

클라이언트에서 처리하면 안전하지 않거나 처리할 수 없는 일은 서버에서 합니다.

| 함수 | 역할 |
|---|---|
| `kakaoLogin` | 카카오 액세스 토큰을 검증(앱 ID 확인)하고 Firebase Custom Token 발급 |
| `deleteAccount` | 회원 탈퇴 시 커플 연결 → 일정 → 프로필 → 인증 계정 순서로 삭제 |
| `onEventCreated` / `onEventUpdated` / `onEventDeleted` | 커플 일정이 바뀌면 상대에게 FCM 푸시 발송 |

<br>

## 💡 기술적 도전과 해결

### 1. 로컬 미러 + 실시간 동기화에서의 중복·삭제 처리

로컬 DB와 실시간 리스너를 함께 쓰면 같은 일정이 중복으로 들어가거나 삭제가 반영되지 않는 문제가 생깁니다.

- **중복 방지**: Drift의 `firebaseId`에 unique 제약을 걸고 upsert(onConflict)로 처리했습니다.
- **삭제 반영**: 리스너가 받은 Firestore 데이터에 없는 로컬 일정은 삭제해, 상대가 지운 일정이 내 화면에서도 사라지게 했습니다.

### 2. 카카오 로그인을 Firebase Auth와 연결

Firebase Auth는 카카오 로그인을 기본으로 제공하지 않습니다. 앱이 받은 카카오 액세스 토큰을 Cloud Function(`kakaoLogin`)으로 보내면, 서버가 카카오 API로 토큰을 검증하고 **이 앱에서 발급된 토큰인지(앱 ID)까지 확인**한 뒤 Custom Token을 내려 줍니다. 다른 앱에서 받은 카카오 토큰으로 로그인하는 것을 막기 위해서입니다. 예전 방식(합성 이메일 계정)으로 가입한 사용자는 같은 uid를 그대로 써서 커플·일정 데이터를 유지합니다.

### 3. 회원 탈퇴 순서

클라이언트에서 `user.delete()`를 호출하면 "최근 로그인" 조건에 걸리기 쉬워서, 탈퇴는 서버(Admin SDK)에서 처리합니다. 이때 **`couples` 문서를 일정보다 먼저 지웁니다.** 일정을 먼저 지우면 일정마다 삭제 트리거가 돌아 파트너에게 삭제 알림이 줄줄이 가기 때문입니다.

### 4. Firestore 보안 규칙과 기능의 균형

"본인 문서만 접근"으로 규칙을 짰더니 필요한 기능이 막히는 일이 있었습니다.

- **작성자 표시**: 상대방의 `users` 문서를 읽어야 하는데 규칙에 막혔습니다(`permission-denied`). 같은 커플인지 확인하는 `isMyPartner` 조건을 추가해 커플끼리는 서로의 프로필을 읽을 수 있게 했습니다.
- **연결 해제**: 한 사람이 양쪽 데이터를 모두 정리하려 하면 "남의 문서 수정 금지" 규칙에 걸립니다. 그래서 **본인 데이터만 정리하고, 상대는 `couples` 문서 삭제를 감지해 스스로 정리**하게 바꿨습니다.

### 5. 오프라인 쓰기와 UI 응답성

오프라인에서 Firestore 쓰기의 Future는 서버에 반영될 때까지 끝나지 않아, `await`하면 일정 저장 화면이 닫히지 않았습니다. 로컬 캐시에는 바로 반영된다는 점을 이용해 쓰기를 `await`하지 않고, 실패는 백그라운드에서 로그로 남기도록 했습니다.

### 6. Riverpod `select`로 불필요한 리빌드 제거

닉네임만 바꿔도 캘린더 전체가 다시 그려지며 깜빡였습니다. 여러 프로바이더가 인증 상태 전체를 구독하고 있었기 때문입니다. `ref.watch(authProvider.select((s) => s.userId))`처럼 **필요한 필드만 구독**하게 바꿔 해결했습니다.

### 7. `skipLoadingOnReload`로 화면 깜빡임 개선

날짜를 바꿀 때마다 `StreamProvider`가 다시 평가되며 로딩 표시가 잠깐 나타났습니다. `skipLoadingOnReload: true`로 다시 불러오는 동안에는 이전 데이터를 유지하게 했습니다.

### 8. 인증 초기화 상태 처리

로그인된 상태로 앱을 켜도 로그인 화면이 잠깐 보였습니다. Firebase가 로그인 상태를 복원하는 동안 "로그아웃"으로 취급됐기 때문입니다. `AuthState`에 **`isInitializing`** 상태를 두고, 그동안 라우터가 스플래시를 유지하게 했습니다.

<br>

## 🧪 테스트

| 파일 | 내용 |
|---|---|
| `test/anniversary_test.dart` | D-day·함께한 날 계산, 100일 단위·N주년 자동 기념일 (사귄 날을 1일째로 세는 규칙 포함) |
| `test/design/screens_golden_test.dart` | 주요 화면 골든 테스트 (로그인, 오늘 일정, 달력, 일정 작성, 기념일, 커플 연결, 설정 등) |

```bash
flutter test
```

<br>

## 🚀 실행 방법

### 사전 준비

- Flutter 3.44.2 (Codemagic 빌드와 같은 버전)
- Firebase 프로젝트 (Authentication, Firestore, Cloud Functions, Cloud Messaging)
- 카카오 개발자 앱 (네이티브 앱 키, 앱 ID)

### 설치

```bash
git clone https://github.com/melkkdev/coupley.git
cd coupley
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # Drift 코드 생성
```

### Firebase 설정

보안을 위해 Firebase 설정 파일은 저장소에 넣지 않았습니다(`.gitignore`). FlutterFire CLI로 만듭니다.

```bash
flutterfire configure
```

필요한 파일
- `lib/firebase_options.dart`
- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`

### Cloud Functions 배포

```bash
cd functions
npm install
firebase deploy --only functions   # KAKAO_APP_ID 입력 (또는 functions/.env에 지정)
```

### 실행

```bash
flutter run
```

<br>

## 📂 프로젝트 구조

```
lib/
├─ main.dart                      # Firebase·카카오 SDK·알림 초기화
├─ app/
│  ├─ app.dart                    # MaterialApp, 동기화 시작
│  ├─ router.dart                 # go_router (인증 상태에 따른 리다이렉트)
│  └─ main_shell.dart             # 하단 탭 (오늘 일정 / 달력 / 기념일 / 설정)
├─ core/
│  ├─ common/                     # 간격, 닉네임 생성기, 공휴일
│  ├─ config/                     # 앱 설정 (카카오 키, 개인정보처리방침 URL)
│  ├─ database/                   # Drift 로컬 DB
│  ├─ design/                     # 공통 UI 컴포넌트
│  ├─ theme/                      # 색상·글꼴
│  ├─ debug/                      # 디버그 빌드 전용 패널
│  └─ services/                   # Firebase, 동기화, 사용자, 커플, 알림 서비스
└─ features/
   ├─ auth/                       # 로그인 (휴대폰·카카오·Google·Apple)
   ├─ calendar/                   # 오늘 일정, 달력, 일정 작성/수정
   ├─ couple/                     # 커플 연결, 초대 코드, 기념일·D-day
   └─ settings/                   # 설정, 알림 설정, 회원 탈퇴
functions/
└─ index.js                       # Cloud Functions (카카오 로그인, 탈퇴, 푸시)
test/
├─ anniversary_test.dart
└─ design/                        # 골든 테스트와 기준 이미지
```

<br>

## 📄 문서

- [docs/INTRODUCTION.md](docs/INTRODUCTION.md) — 앱 소개
- [docs/FEATURES.md](docs/FEATURES.md) — 화면별 기능·기획 정리

<br>

## 👤 만든 사람

- GitHub: [@melkkdev](https://github.com/melkkdev)

<br>

---

<sub>Flutter와 Firebase로 만든 개인 프로젝트입니다. 기획부터 설계, 개발, 스토어 출시 준비까지 혼자 진행했습니다.</sub>
