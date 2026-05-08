# 개인정보처리방침 (Privacy Policy)

**최종 업데이트:** 2026-05-07
**서비스 제공자:** Betaflow / Alphacode Team (서울 빅데이터 콘테스트 출품작)
**앱 이름:** Seoul Flow (Bundle ID: com.betaflow.seoulflow)

---

## 한 줄 요약

Seoul Flow 는 **로그인을 위해서만** 최소한의 사용자 식별 정보를 사용하며, **광고·추적·분석 SDK 를 일체 사용하지 않습니다.** 모든 통신은 HTTPS 로 보호됩니다.

---

## 1. 수집하는 정보

### 1.1 로그인 시 수집 (필수)
사용자가 **Sign in with Apple** 또는 **Continue with Google** 로 로그인 시 다음 정보가 수집됩니다:

| 항목 | 출처 | 보관 위치 |
|---|---|---|
| Firebase UID | Firebase Auth (Google LLC) | Firebase + 자체 DB |
| 이메일 주소 | Apple/Google 로그인 제공 | 자체 DB |
| 이름 (제공한 경우) | Apple/Google 로그인 제공 | 자체 DB |
| 프로필 사진 URL (Google 만) | Google 로그인 제공 | 자체 DB |
| 로그인 제공자 (apple/google) | 자동 | 자체 DB |

> **Apple "Hide My Email" 사용 시**: Apple 이 발급하는 relay 이메일(@privaterelay.appleid.com) 만 받습니다. 실제 이메일은 알 수 없습니다.

### 1.2 자동 수집 — **없음**
- 광고 식별자 (IDFA): 수집하지 않습니다
- 사용 분석 (Google Analytics 등): 비활성화 (GoogleService-Info.plist 에 `IS_ANALYTICS_ENABLED=false` 명시)
- 위치 정보: 사용자가 "내 주변 코스" 기능을 명시적으로 사용할 때만 일시 전송 (저장 안 함)
- 기기 식별자, IDFV: 수집하지 않습니다

### 1.3 사용자 입력
- DNA 퀴즈 답안 / 저장한 코스: **기기 내 UserDefaults 저장**, 서버 미전송
- 통역·채팅 텍스트: API 서버에 전송 (응답 생성 목적), 서버 측 보관 안 함

---

## 2. 데이터 사용 목적

수집된 로그인 정보는 오직 다음 목적에만 사용됩니다:
- 사용자 인증 및 세션 유지
- 저장 데이터(추후 클라우드 동기화 시) 와 사용자 매핑
- 사용자 본인 요청에 의한 계정 관리 및 삭제 처리

**광고, 마케팅, 외부 판매, 프로파일링에는 일체 사용되지 않습니다.**

---

## 3. 권한 사용 (Permissions)

본 앱은 별도 시스템 권한을 요구하지 않습니다 (마이크·위치·사진첩 등 모두 미사용).
로그인 외에 사용자 기기에서 별도로 수집하는 정보가 없습니다.

---

## 4. 데이터 보관 및 삭제

### 4.1 보관 기간
- **계정 정보**: 사용자가 계정을 삭제할 때까지
- **기기 로컬 데이터** (DNA, 저장 코스): 앱 삭제 또는 설정 "초기화" 시 즉시 삭제
- **API 요청/응답**: 서버 측 비보관

### 4.2 계정 삭제 (Apple App Store 가이드 5.1.1(v) 준수)
앱 내 **설정 → 계정 → "계정 삭제"** 1번 탭으로 영구 삭제 가능:

1. 자체 DB 의 사용자 row 즉시 삭제
2. Firebase Authentication 계정 삭제
3. Apple Sign-In 으로 가입한 경우 **Apple authorization token 회수** (revoke) 처리
4. 기기 로컬 데이터 (UserDefaults) 초기화

**되돌릴 수 없습니다.** 처리 즉시 완료됩니다 (대기 기간 없음).

---

## 5. 제3자 제공

### 사용 중인 외부 서비스
| 서비스 | 제공자 | 데이터 | 약관 |
|---|---|---|---|
| Firebase Authentication | Google LLC | 이메일, UID | https://firebase.google.com/terms |
| Sign in with Apple | Apple Inc. | Apple ID, 이메일 (선택) | https://www.apple.com/legal/privacy |
| Google Sign-In | Google LLC | Google 계정, 이메일, 이름, 사진 | https://policies.google.com/privacy |
| Google Cloud Run | Google LLC | API 호스팅 (Asia-Northeast3 — 서울 리전) | https://cloud.google.com/terms/cloud-privacy-notice |

### 광고 SDK / 분석 SDK
**없음.** Firebase Analytics 도 비활성화되어 있습니다.

---

## 6. 아동 보호 (COPPA / 한국 청소년 보호)
13세 미만 아동의 정보를 의도적으로 수집하지 않습니다. App Store 연령 등급은 4+ 입니다.

---

## 7. 보안
- 모든 네트워크 통신은 **HTTPS** (TLS 1.2+) 만 사용 (App Transport Security 준수)
- Firebase ID 토큰은 **1시간 만료**, SDK 가 자동 갱신
- 모든 API 요청은 Bearer 토큰 인증으로 보호

---

## 8. 사용자의 권리
- **계정 삭제**: 앱 → 설정 → "계정 삭제"
- **로그아웃**: 앱 → 설정 → "로그아웃"
- **DNA/코스 초기화**: 앱 → 설정 → "DNA 다시 검사" / "모두 삭제"
- **Apple Sign-In 권한 회수**: iPhone 설정 → Apple ID → 로그인 사용 항목 → Seoul Flow → 사용 중지

---

## 9. 변경 사항
이 정책은 앱 업데이트 시 변경될 수 있습니다. 변경 시 본 문서 상단의 일자를 갱신합니다.

---

## 10. 연락처
- GitHub Issues: https://github.com/AlphacodeTeamProject/seoul-bigdata-contest-test-app/issues
- Email: rushdino@gmail.com

---

## In English (Summary)

### What we collect
- **Login data** (required): Firebase UID, email, name (if provided), provider name. Stored in Firebase Authentication and our own database (Google Cloud SQL, Asia-Northeast3 / Seoul region).
- **Apple "Hide My Email"**: We only receive the relay email; we never see your real address.
- **No advertising IDs, no analytics SDKs, no tracking.** Firebase Analytics is disabled.

### Account deletion
Tap **Settings → Delete Account** in the app. We immediately:
1. Delete your row from our database
2. Delete your Firebase Authentication account
3. Revoke the Apple authorization token (if signed in with Apple)
4. Clear local device data

### Third-party services
- Firebase Authentication (Google LLC) — auth only
- Sign in with Apple (Apple Inc.)
- Google Sign-In (Google LLC)
- Google Cloud Run (Google LLC) — API hosting in Seoul region

### Contact
- GitHub: https://github.com/AlphacodeTeamProject/seoul-bigdata-contest-test-app/issues
- Email: rushdino@gmail.com
