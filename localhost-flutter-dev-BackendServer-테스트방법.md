### localhost의 dns를 local.xmash.shop으로 바꾼다

> 윈도우 : C:\Windows\System32\drivers\etc\hosts 파일 메모장 관리자 권한으로 켜서 수정

> mac : 맥개발자가 파일 경로 찾아서 적어두셈~

```
# localhost name resolution is handled within DNS itself.
	127.0.0.1       local.xmash.shop <- 여기를 수정
```

### 터미널에 아래 명령어 입력
```
flutter run -d chrome --web-port 8080 --web-hostname local.xmash.shop --web-renderer html --web-browser-flag="--disable-web-security" --web-browser-flag="--disable-features=BlockInsecurePrivateNetworkRequests"
``` 


프록시 서버로 요청 중개해줘서 막는 방법도 있지만 이게 제일 간단함. 
* 기존 프론트 webApp local test 방법