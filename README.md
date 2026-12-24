# Hyper Launcher · 하이퍼 런처

An unofficial Android ARM64 launcher under development for users who own **Minecraft: Java Edition**.

정품 **Minecraft: Java Edition** 이용자를 위해 개발 중인 비공식 Android ARM64 런처입니다.

**Version:** `0.13.0-alpha`  
**Target game version:** `26.4.1` — full game compatibility is not yet verified.  
**Development device:** Samsung Galaxy S21 Ultra 5G, Mali-G78.

Hyper Launcher is an independent project. It is not affiliated with or endorsed by Mojang Studios, Microsoft, or any Minecraft server operator.

---

## English

### Overview

Hyper Launcher prepares an Android runtime and launch path for Minecraft: Java Edition, with device diagnostics, experimental mobile controls, and account authentication for legitimate game owners.

The current implementation combines:

- **Java:** Android interface, lifecycle, browser authentication, touch controls, and JVM integration.
- **C/JNI:** Native runtime bridge and launch argument handoff.
- **Rust:** Device-based performance recommendations, including memory and thermal constraints.
- **SDL3, LWJGL and MobileGlues:** Experimental graphics and input compatibility for the Java launch path.

The project is currently an alpha. A successful diagnostic does not establish full Minecraft compatibility or gameplay performance.

### Current status

| Area | Status |
| --- | --- |
| Android ARM64 Java 25 startup | Passed on the development device |
| App-internal, one-use launch argument handoff | Passed in the standalone entry rehearsal |
| LWJGL automatic OpenGL loading and pixel readback | Passed on Mali-G78 through MobileGlues |
| SDL input reception | W, jump, mouse movement, and left-click press/release observed |
| Multi-touch control panel | Implemented; other controls and actual gameplay need further testing |
| Local PKCE validation and callback registration | Passed on the development device |
| Microsoft / Xbox / Minecraft authentication pipeline | Implemented; live authentication remains unverified |
| Minecraft Services application approval | Not yet granted; preparing an application |
| Full Minecraft startup and world loading | Unverified |
| Multiplayer and server resource packs | Unverified |
| Gameplay FPS and sustained thermal performance | Not measured |

### Authentication and API access

Browser sign-in uses **OAuth Authorization Code Flow with PKCE (S256)**. A Device Code Flow option is also implemented.

Both paths continue through:

1. Microsoft authentication.
2. Xbox Live authentication.
3. XSTS authorization.
4. Minecraft Services authentication.
5. Game entitlement and Java Edition profile verification.
6. An in-memory session for the experimental Java launch path.

Minecraft Services API access is requested to validate this flow for the project's own application registration. Azure app registration, local PKCE diagnostics, and Minecraft Services approval are separate steps. The project does not claim approval or completed live authentication.

Users enter account passwords on Microsoft's official sign-in page. The launcher does not collect those passwords. Its authentication code keeps tokens in application memory and excludes them from exported diagnostic logs. Refresh tokens are not requested by the current implementation.

The launch path is designed to require verified game access and a valid Java profile. Official game-file downloads require a valid session and explicit user confirmation, followed by file size and hash checks. Minecraft game files and game assets are not bundled with this project.

### Diagnostic results

Device logs supplied for version `0.13.0-alpha` contain:

```text
HYPER_HANDOFF_TICKET_PASS
HYPER_HANDOFF_PACKET_PASS
HYPER_ENTRY_MAIN_ARGS_PASS
HYPER_ENTRY_GL_AUTO_PASS
HYPER_INPUT_SDL_PASS
HYPER_ENTRY_FINAL_PASS
HYPER_PKCE_CALLBACK_PASS
```

The entry rehearsal runs project-owned test code with public arguments. It does not load the Minecraft client or use an account. The input probe records event categories and matched releases; physical input can also satisfy it.

The local PKCE diagnostic checks state validation, replay rejection, S256, one-use exchange, and Android callback manifest resolution. It does not contact Microsoft or test an actual browser redirect.

Host tests previously passed:

- Touch input state: **29/29** synthetic checks.
- Input probe tracker: **9/9** synthetic checks.
- Browser PKCE and mock authentication: **34/34** synthetic checks.

An LWJGL Java/native version compatibility warning remains visible. The tested functions passed, but broader native compatibility remains unverified. Earlier synthetic frame-submission measurements are not Minecraft FPS.

### Rust and Horizon scope

The Rust core currently computes performance recommendations. It does not replace Minecraft's Java game code or provide an embedded game engine.

The Horizon integration currently detects and opens a separately installed reference Android application. Horizon engine code is not embedded, and Hyper Launcher does not share authentication tokens with that external app. Horizon Android compatibility with the target game version and servers remains unverified.

### Repository layout

```text
app/             Android application, native bridges, assets and bundled libraries
rust-core/       Rust performance planning core
probe-src/       JVM diagnostic source
graphics-src/   Graphics, entry and input diagnostic source
tools/          Build scripts
tests/          Host tests and recorded results
docs/           Setup documentation
third_party/    Third-party source archives and notices
```

See [login setup](docs/LOGIN_SETUP_KO.md) and [recorded test results](tests/RESULTS.txt) for implementation details. Older result entries describe their respective versions; the status above includes the later device logs.

### Build notes

The Android project declares `minSdk 28`, `compileSdk 35`, `targetSdk 34`, and the `arm64-v8a` ABI. This configuration does not guarantee compatibility with every device meeting those values.

The manual APK packaging script is [tools/build-apk.sh](tools/build-apk.sh). It requires Android SDK tools, ECJ, prepared native libraries and diagnostic JARs, and a signing configuration. Rust and diagnostic rebuild scripts are also included under `tools/`. A complete source rebuild requires their individual toolchains and dependencies.

The alpha build configuration references a development keystore. Do not publish a private signing key with a public repository. Configure a separately managed signing key for your build. Changing the signing certificate requires updating the registered Android OAuth redirect and the application's matching callback configuration.

### Next development steps

- Submit the project's application registration for Minecraft Services review.
- Validate live browser sign-in and all downstream account checks after access is approved.
- Test full client startup, title screen, world loading, and mobile controls.
- Resolve remaining native compatibility issues.
- Measure actual gameplay, resource-pack behavior, memory use, and sustained performance.

Third-party components retain their respective licenses. Bundled notices are located in [app/src/main/assets/notices](app/src/main/assets/notices). No license for third-party material is replaced by this README.

---

## 한국어

### 프로젝트 소개

Hyper Launcher는 정품 Minecraft: Java Edition 이용자를 위해 Android 실행 환경과 게임 실행 경로를 준비하는 프로젝트입니다. 기기 진단, 실험적인 터치 조작, 계정 인증 기능을 개발하고 있습니다.

Android 화면·인증·입력과 JVM 연동에는 Java, 네이티브 연결에는 C/JNI, 기기 상태에 따른 성능 설정 추천에는 Rust를 사용합니다. 그래픽·입력 호환 경로는 SDL3, LWJGL, MobileGlues를 기반으로 합니다.

현재는 알파 버전입니다. Mojang Studios, Microsoft 및 특정 서버 운영자와 제휴하거나 공식 승인을 받은 런처라는 의미가 아닙니다.

### 현재 확인된 상태

Galaxy S21 Ultra 5G에서 Java 25 구동, 일회용 실행 인자 전달, 자동 OpenGL 로딩과 픽셀 검증을 통과했습니다. SDL에서 W·점프·마우스 이동·좌클릭 누름과 해제를 수신한 로그도 확인했습니다.

PKCE 자체 진단의 state 검증, 재사용 차단, S256, 일회용 교환, Android 콜백 등록 확인도 통과했습니다. 이 진단에는 실제 계정이나 Microsoft 서버 요청이 사용되지 않았으며, 실제 브라우저 로그인 후 앱 복귀는 아직 검증되지 않았습니다.

실제 계정 인증, Minecraft 전체 실행, 월드 로딩, 서버 접속, 리소스팩 및 게임 FPS는 미검증입니다. LWJGL Java·네이티브 버전 호환성 경고도 남아 있습니다. 이전 합성 렌더링 결과를 실제 게임 FPS로 해석하면 안 됩니다.

### 로그인과 정품 확인

Microsoft 공식 브라우저에서 Authorization Code Flow와 PKCE를 사용하는 로그인 및 기존 장치 코드 로그인 경로를 구현했습니다. 이후 Xbox Live → XSTS → Minecraft Services → 게임 이용 권한·Java 프로필 확인으로 이어집니다.

Minecraft Services 사용 승인은 아직 받지 않았으며 신청을 준비하고 있습니다. Azure 앱 등록, PKCE 자체 진단, Minecraft Services 사용 승인은 각각 별도의 단계입니다.

비밀번호는 Microsoft 공식 로그인 페이지에서 입력하며 런처는 이를 수집하지 않습니다. 현재 인증 코드는 토큰을 앱 메모리에 보관하고 내보내는 진단 로그에서는 제외합니다. 갱신 토큰은 요청하지 않습니다.

공식 게임 파일은 유효한 정품 세션과 사용자의 명시적인 동의 후 다운로드하고 크기·해시를 확인하도록 구현했습니다. 프로젝트에는 Minecraft 게임 본체나 게임 자산을 포함하지 않습니다.

### Rust 및 Horizon 구현 범위

현재 Rust 코어는 기기 상태에 따른 성능 설정 추천을 담당합니다. Java 게임 코드를 Rust로 변환하거나 게임 엔진을 내장한 상태는 아닙니다.

Horizon 연결은 별도 설치된 참조 Android 앱을 감지해 여는 기능까지 구현했습니다. 해당 앱에 인증 토큰을 전달하지 않으며, 목표 버전·서버와의 호환성은 추가 검증이 필요합니다.

### 테스트와 개발 계획

기록된 호스트 모의 테스트는 터치 상태 29/29, 입력 진단 추적 9/9, PKCE·인증 34/34 통과입니다. 실제 기기 로그의 성공 마커와 세부 조건은 위 영어 설명을 참고하세요.

다음 작업은 Minecraft Services 사용 승인 신청, 실제 로그인 검증, 게임 전체 실행, 터치 조작 점검, 네이티브 호환성 수정, 실제 게임 성능 측정입니다.

자세한 내용은 [로그인 설정 안내](docs/LOGIN_SETUP_KO.md), [테스트 기록](tests/RESULTS.txt), `tools/`의 빌드 스크립트를 참고하세요. 공개 저장소에는 개인 서명 키를 올리지 않아야 하며, 빌드에 사용할 서명 키를 별도로 설정해야 합니다. 서명 인증서를 바꾸면 Android OAuth 리디렉션 등록과 앱의 콜백 설정도 함께 갱신해야 합니다.

제3자 구성 요소에는 각 구성 요소의 라이선스가 적용되며, 포함된 고지는 [app/src/main/assets/notices](app/src/main/assets/notices)에서 확인할 수 있습니다.
