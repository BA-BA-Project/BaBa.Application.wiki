# 🏗 Android SDK & 빌드 환경

<details> <summary> minSdk 28 </summary>

- **Android 9 (Pie) 이상을 지원**.
- 최신 보안 패치 및 Jetpack 라이브러리를 원활하게 활용 가능.

</details>

<details> <summary> targetSdk 33 </summary>

- 최신 Google Play 배포 정책, 최신 안드로이드 기능 및 보안 정책 적용.
    - **Google Play 배포 정책 준수**
        - 현재 Google Play는 신규 앱의 `targetSdkVersion 33` 이상을 요구.
    - **최신 보안 정책 준수**
        - Android 13(API 33)부터 **권한이 강화된 알림 시스템**이 도입됨 (`POST_NOTIFICATIONS` 권한).

</details>

<details> <summary> compileSdk 33 </summary>

1. **최신 Android 기능 및 API 활용 가능**
    - `compileSdk 33`을 사용하면 **Android 13(API 33)의 모든 기능과 최적화된 API를 활용 가능**.
    - 최신 **Material3 UI 요소**, **Credential Manager API**, **Photo Picker 개선** 등의 기능을 지원.
2. **호환성 문제 예방**
    - 최신 SDK로 컴파일하면 **경고 메시지를 사전에 확인하고, 안정적인 동작을 보장할 수 있음**.
3. **Google Play 요구 사항 대비**
    - 향후 Android 업데이트 시 **문제 발생 가능성을 최소화**할 수 있음.

</details>

<details> <summary> JVM Target: Java 8 </summary>

1. **안정적인 Kotlin 컴파일**
    - Java 8은 오랜 기간 사용된 안정적인 버전으로, **Android SDK와의 호환성이 뛰어남**.
    - 최신 JDK 기능을 사용하지 않지만, **안정성과 널리 검증된 성능을 제공**.
2. **Gradle & Kotlin DSL 호환성**
    - 현재 프로젝트에서는 **Gradle 7.x 및 Kotlin 1.8.10 버전과의 안정적인 동작을 위해 Java 8을 유지**.

</details>

---

# 📝 Language & 아키텍처

<details> <summary> Kotlin </summary>

- **간결한 문법과 강력한 타입 안정성** 제공.
- **Null Safety, Coroutine 지원, DSL 활용 가능**.
- **Jetpack과 최신 Android API는 Kotlin-first**.

</details>

<details> <summary> UI: Android View System </summary>

- **Jetpack Compose가 아닌 기존 Android View System(XML + ViewBinding) 사용**.

1. **팀원들의 Jetpack Compose 경험 부족**
    - 프로젝트의 생산성을 유지하기 위해 **모든 팀원이 익숙한 View System을 선택**.
    - Jetpack Compose를 도입하면 학습 비용이 높아지고, **초반 개발 속도가 크게 저하될 가능성이 있음**.

2. **안정성과 성숙한 생태계**
    - 기존 View System은 **오랜 기간 안정적으로 사용된 검증된 UI 프레임워크**.
    - Compose는 상대적으로 최신 기술로, **일부 Jetpack 라이브러리와의 호환성 이슈가 여전히 존재**.

현재 프로젝트에서는 **팀원의 기술 스택, 안정성, 생태계** 등을 고려하여 View System을 선택**하였으며,  
추후 Jetpack Compose 학습 후 점진적 도입을 검토할 예정.

</details>


<details> <summary> MVVM (Model-View-ViewModel) </summary>

![img.png](img.png)

- **단일 액티비티 + 멀티 프래그먼트 구조**
- **ViewModel을 활용하여 UI 상태 관리 최적화**
- **Hilt 기반의 의존성 주입 적용**

</details>

---

# 📚 주요 라이브러리

## ✅ DI (의존성 주입)

<details> <summary> Hilt </summary>

- **Dagger 기반의 공식 DI 라이브러리**.
- **안정적이고 효율적인 의존성 주입을 제공**.
- **ViewModel, WorkManager, Retrofit 등의 의존성을 쉽게 관리 가능**.

</details>

---

## ✅ Jetpack 라이브러리

<details> <summary> Lifecycle </summary>

- **LifecycleScope를 활용하여 Lifecycle-aware한 코루틴 실행 가능**.
- `viewModelScope.launch {}` → **ViewModel 내부에서 안전하게 비동기 작업 가능**.

</details>

<details> <summary> ViewPager2 </summary>

- **RecyclerView 기반의 성능 최적화된 ViewPager2 사용**.
- **Drag & Drop 지원**, **RTL(Right-to-Left) 지원**.

</details>

<details> <summary> Navigation Component </summary>

- **Fragment 간 안전한 네비게이션을 제공**.
- **SafeArgs 플러그인을 사용하여 타입 안전성을 보장**.
- `navigation-fragment-ktx` 및 `navigation-ui-ktx`를 활용.

</details>

<details> <summary> Splash Screen API </summary>

- **Android 12(API 31) 이상에서 일관된 스플래시 화면 제공**.
- **앱 로딩 시 로고 애니메이션 및 전환 효과 제공**.

</details>

<details> <summary> Fragment KTX </summary>

- **Fragment 간 안전한 트랜잭션을 수행할 수 있도록 지원**.
- `fragment-ktx`를 사용하여 간결한 코드로 FragmentManager 및 ViewModel 연동.

</details>

<details> <summary> Activity KTX </summary>

- **Activity 내에서 ViewModel 및 Lifecycle Owner를 간편하게 연동 가능**.
- `activity-ktx`를 활용하여 `by viewModels()`를 통한 ViewModel 주입 지원.

</details>

<details> <summary> Security Crypto </summary>

- **안전한 로컬 데이터 암호화를 위해 사용**.
- `security-crypto-ktx:1.1.0-alpha05`를 적용하여 **앱 내 저장 데이터를 보안 강화**.

</details>

<details> <summary> CameraX </summary>

- **Jetpack에서 공식 지원하는 카메라 API**.
- `camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`, `camera-extensions` 활용.
- **ML Kit 및 이미지 처리 기능과 연동 가능**.

</details>

<details> <summary> RecyclerView Selection </summary>

- **RecyclerView 항목을 터치 또는 드래그하여 다중 선택 가능**.
- **사용자 경험 향상을 위한 직관적인 UI 제공**.

</details>

<details> <summary> ExifInterface </summary>

- **사진 및 미디어 파일의 메타데이터(위치 정보, 촬영 정보 등)를 읽을 수 있도록 지원**.
- **이미지 회전 문제를 해결하는 데 유용**.

</details>

---

## ✅ 네트워크

- **Retrofit** (`com.squareup.retrofit2:retrofit:2.9.0`)
- **OkHttp** (`com.squareup.okhttp3:okhttp:4.10.0`)

---

## ✅ JSON 직렬화

<details> <summary> Gson </summary>

- **Retrofit과 함께 사용하여 JSON 데이터 변환**.

</details>

---

## ✅ 이미지 로딩

- **Glide** (`com.github.bumptech.glide:glide:4.15.0`)
- **CircleImageView** (`de.hdodenhof:circleimageview:3.1.0`)

---

## ✅ 애니메이션

<details> <summary> Lottie </summary>

- **JSON 기반의 벡터 애니메이션을 구현 가능**.

</details>

---

# 🚀 비동기 처리

<details> <summary> Kotlin Coroutines </summary>

- **비동기 작업을 간결하고 안정적으로 처리할 수 있도록 지원**.

</details>

---

# 🔍 테스트

- **JUnit4 (`junit:junit:4.13.2`)**
- **JUnit5 (`org.junit.jupiter:junit-jupiter`)**
- **Espresso (`androidx.test.espresso:espresso-core:3.5.1`)**

---

# 🎯 모듈 구성

- 현재 단일 모듈(`app`) 구조를 사용 중.
- **향후 멀티 모듈 프로젝트로 확장 가능성 있음**.

---

# 🚀 추가 기능 및 서비스

<details> <summary> 카카오 로그인 (카카오 SDK 적용) </summary>

### 📌 적용 이유
1. **국내 사용자 기반**  
   - 카카오 로그인은 국내에서 가장 널리 사용되는 SNS 로그인 방식 중 하나.
   - 별도의 회원가입 없이 **카카오 계정으로 간편 로그인 가능**.

2. **OAuth 2.0 기반의 안전한 인증**  
   - OAuth 2.0 표준을 따르며, **보안성이 높은 인증 방식 제공**.
   - `v2-user`, `v2-talk`, `v2-share`, `v2-friend` SDK 적용.

3. **카카오톡과의 연동 기능 제공**  
   - 카카오톡을 통한 **친구 목록 조회**, **메시지 공유**, **소셜 피커 기능 지원**.
   - **카카오톡 공유(SDK 연동) 기능**을 통해 앱 내 콘텐츠 공유 가능.

</details>

<details> <summary> CameraX 적용 (카메라 기능 제공) </summary>

### 📌 적용 이유
1. **Jetpack 공식 카메라 라이브러리**  
   - CameraX는 Jetpack에서 공식 지원하는 카메라 API로, **안정적인 기능 및 지속적인 업데이트 제공**.

2. **백그라운드에서 효율적인 카메라 활용 가능**  
   - 기존 Camera API 대비 **적은 코드로 카메라 기능 구현 가능**.
   - `camera-core`, `camera-camera2`, `camera-lifecycle` 등을 활용하여 **앱의 생명주기에 맞춘 카메라 제어 가능**.

3. **ML Kit 및 이미지 처리 기능과 연동 가능**  
   - CameraX는 Google의 **ML Kit(텍스트 인식, 바코드 스캔, 얼굴 인식)** 과 원활하게 연동 가능.
   - 사용자가 촬영한 이미지를 실시간으로 처리할 때 유용.

4. **CameraX View 및 Extensions 활용 가능**  
   - `camera-view` 라이브러리를 사용하면 **Camera Preview 및 캡처 기능을 손쉽게 구현 가능**.
   - **HDR, Night Mode 등의 확장 기능(CameraX Extensions) 지원**.

</details>