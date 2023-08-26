# Distribution
가슴속 3천원 iOS 프로젝트는 XcodeCloud에서 TestFlight를 사용하여 배포를 하고있습니다.

## 주의사항
- App Store Connect 권한이 없다면 프로젝트 오너에게 권한을 요청해주세요.
- Xcode Cloud를 사용하기 때문에 권한이 없다면 사용할 수 없습니다.

## 1. 개발버전 배포
- 현재 가슴속 3천원은 개발(Dev)버전과 상용(Production)버전 두가지가 존재합니다.
- 내부 배포 및 테스트를 위해선 개발버전을 사용해주세요.
- 앱스토어 커넥트 XCodeCloude에서 아래와 같이 진행합니다.
![Screenshot 2023-08-26 at 10 36 39 AM](https://github.com/3dollar-in-my-pocket/3dollars-in-my-pocket-ios/assets/7058293/9ea47e3d-ac0b-4556-aef4-c0550c56f98e)


![Screenshot 2023-08-26 at 10 37 24 AM](https://github.com/3dollar-in-my-pocket/3dollars-in-my-pocket-ios/assets/7058293/d2d81be6-ae43-4f23-bc76-42cbc52859a1)
- 원하는 브랜치 선택 후 빌드 시작 버튼
- 클라우드에서 진행되기 때문에 평균 20~30분 가량의 시간이 소요됩니다.


## 2. 정기 배포
- 매주 수요일 오후 6시에 실행되고 develop 브랜치 기준으로 개발버전 앱 배포가 실행됩니다.