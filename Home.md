# 📍개요

본 레포지토리는 react-native-cameraroll 를 fork한 레포지토리입니다.

클래스팅에서(2023.02.16 기준) react-native-cameraroll은 뉴클래스 웹뷰에서 이미지 다운로드(iOS한정) 및 클래스톡(스트림챗에서 사용중)에서
사용중에 있습니다.

react-native-cameraroll [5.0.0](https://github.com/react-native-cameraroll/react-native-cameraroll/releases/tag/v5.0.0) 버전부터 breaking changes가 존재하고, breaking changes를 대응하기 위해서는 스트림챗을 커스터마이징 해야하는 어려움이 있기에, 클래스팅 앱에서 사용중인 4.1.2 버전을 기반으로 
master 브랜치가 설정되어 있습니다. 

# 🚀 배포

기존 https://github.com/react-native-cameraroll/react-native-cameraroll 라이브러리를 커스터마이징하여 사용하고 있으며,  
NPM 을 통해 내려받아 사용하는 것이 아닌, 본 레포의 태그를 기준으로 내려받아 사용하고 있습니다.

배포 절차는 아래와 같습니다.

```
1. classting 브랜치에서 작업 브랜치 생성 & 코드 변경
2. 위에서 작업한 내용 PR
3. classting 브랜치에 작업된 내용이 merge 된 후 배포 여부 결정
4. 배포 진행이 필요할 경우 !! classting 브랜치 !!에서 아래 절차 진행
  4-1. package.json 의 버전 변경 (배포하고자 하는 버전)
  4-2. 아래 명령어 입력하여 빌드/릴리즈 커밋/태그 생성 (package.json 버전과 일치하도록 명령어를 입력합니다)

  yarn release 11.0.2-ct.2

5. 배포 완료
```

태그가 정상적으로 push 되었다면, 필요한 프로젝트에서 아래와 같이 내려받아 사용할 수 있습니다.

```js
// package.json
{
  "dependencies": {
    "@react-native-community/cameraroll": "github:classtinginc/react-native-cameraroll#4.1.2-ct.1"
  }
}
```
