## 1. 등록
https://developers.naver.com/apps/#/register

 - 애플리케이션 이름은 적당한 것을 넣습니다. 위에서는 `translate` 이라고 입력했습니다.
 - 사용 API는 `Papago NMT 번역`을 선택합니다.
 - 비로그인 오픈 API 서비스 환경은 `Web 설정`을 하고 웹서비스 URL은 `http://localhost`을 입력합니다.


## 2. ClientId와 Client Secret을 확인한다.
https://developers.naver.com/apps/#/list 에서 저장된 `Client ID`와 `Client Secret`을 확인한다.


## 3. 설정에서 다음과 같이 확인한 `Client ID`와 `Client Secret`을 설정하고 저장한다.
```json
{ 
  // ...
  "translator.naver.clientId": "확인한 Client ID",
  "translator.naver.clientSecret": "확인한 Client Secret"
  // ...
}
``
