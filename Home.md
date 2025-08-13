## <img width="40" height="40" alt="주인장앱아이콘" src="https://github.com/user-attachments/assets/dc9d8904-c2ca-4236-afdf-b42c86f0b4d9" /> 주인장 - 부동산 매물 기록

주인장은 부동산 임장 정보를 사진, 음성, 체크리스트 등으로 손쉽게 기록하고 관리할 수 있는 앱입니다. 임장 점수 비교와 기록 공유 기능을 통해 개인 메모를 넘어 임장 정보를 함께 나누는 커뮤니티를 제공합니다.

> #### **💡 주인장에서 임장이란?**
>  집을 직접 보러 가서 사진 찍고, 상태 체크하고, 비교·기록하는 활동


<br>


## 주요 기능
| 임장 페이지 생성 | 사진, 녹음, 메모 추가 | 맞춤형 체크리스트 작성 |
|:---:|:---:|:---:|
|<img src="https://github.com/user-attachments/assets/e4194f25-dcdd-45b4-b0a7-a0edb336c7a7" width="175" >|<img src="https://github.com/user-attachments/assets/0e2cbca6-33c4-4490-9f5f-533d94b63fde" width="175">|<img src="https://github.com/user-attachments/assets/f880272f-506b-4f22-bf6a-7e663214b90b" width="175" >|

| 임장 정보 커뮤니티 | 공유된 임장 정보 상세보기 | 나의 임장 정보 공유 | 
|:---:|:---:|:---:|
|<img src="https://github.com/user-attachments/assets/6b2c446a-15b8-4056-b2b5-ce0c71f4252f" width="175" >|<img src="https://github.com/user-attachments/assets/cb573496-802e-4ef1-8758-075aaa8b1be4" width="175" >|<img src="https://github.com/user-attachments/assets/f0901223-f60a-40ed-ab94-32b9fc7b187c" width="175" >|



<br>


## 개발 환경
- Swift 5.0
- iOS 16.0 +
- Xcode 16.0.0


<br>

## 사용 기술 및 라이브러리
- `UIKit` `SnapKit` `Then`
- `ReactorKit` `RxSwift`
- `Alamofire` `Firebase`
- `Realm`
- `Tuist`


<br>


## 프로젝트 구성
- 
- 


<br>


## 프로젝트 구조 설계
- Application : AppDelegate, SceneDelegate 등 앱 생명주기 관리
- Common : 공통으로 사용하는 Enum, Extensions, Protocol
- Components : 재사용 가능한 View 컴포넌트 모음
- Manager : 인앱결제, 녹음·재생, Firebase 연동 등 주요 서비스 로직 관리
- Model : Request/Response 구조체 (Decodable, Encodable)
- Network : 네트워크 관련 모음
- Repository : 레포지토리 패턴 기반 데이터 접근 계층
- Storage : 로컬 데이터 저장소 (UserDefaultsManager)
- UserInterface : UI Scene모음
  - View : ViewController, 메인 뷰, 서브뷰 관리
  - Reactor : ReactorKit에서 사용하는 Reactor 클래스

```
Project

├── 📂 juinjang
│   └── 📂 Project
│       ├── 📂 Application
│       │   └── AppDelegate, SceneDelegate 등 앱 생명주기 관리
│       ├── 📂 Common
│       │   └── 공통으로 사용하는 Enum, Extensions, Protocol
│       ├── 📂 Components
│       │   └── 재사용 가능한 View 컴포넌트 모음
│       ├── 📂 Manager
│       │   └── 인앱결제, 녹음·재생, Firebase 연동 등 주요 서비스 로직 관리
│       ├── 📂 Model
│       │   └── Request/Response 구조체 (Decodable, Encodable)
│       ├── 📂 Network
│       │   └── 네트워크 관련 클래스 (BaseURL, APIManager, NetworkMonitor, TargetType 등)
│       ├── 📂 Repository
│       │   └── 레포지토리 패턴 기반 데이터 접근 계층
│       ├── 📂 Storage
│       │   └── 로컬 데이터 저장소 (UserDefaultsManager 등)
│       └── 📂 UserInterface
│           ├── 📂 View
│           │   └── ViewController, 메인 뷰, 서브뷰 관리
│           └── 📂 Reactor
│               └── ReactorKit에서 사용하는 Reactor 클래스
└── 📂 Core
    └── 📂 Project
        └── 📂 Common
            └── 📂 AnalyticsManager
                ├── AnalyticsEvent
                └── AnalyticsManager
```
