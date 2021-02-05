Language : [English](https://github.com/dapucita/haxbotron/wiki/How-to-Configure-Initially), Korean(한국어)

***

_This manual is written in Korean._
# 사전에 미리 설정하기
봇에 관련된 여러 옵션들에 대해 설정을 미리 할 수 있습니다.

설정을 바꾸더라도 다시 빌드(컴파일)할 필요가 없어 편리합니다.

*이전 버전에서 지원하던 `트윅(tweaks)` 기능도 이 방식으로 통합되었습니다.*

## 설정하는 방법
먼저 `게임 서버(core)`가 위치한 디렉토리에 `.env` 파일을 생성해야 합니다.

`.env` 파일을 생성한 후 텍스트 편집기로 열어 필요한 설정을 기입한 후 저장하면 됩니다.

설정을 지정한 후에는 다시 빌드(컴파일)할 필요는 없지만, 변화를 반영하기 위해 봇을 재시작해야 합니다.

직접 설정하기 어렵다면 같이 배포되는 `.env.sample` 파일을 참고하면 됩니다.

### 주의사항
`.env` 파일을 다른 사람과 공유하는 것은 권장되지 않는 행위입니다.

특히 민감한 정보를 담아두었다면 외부로 유출되지 않도록 주의하는 것이 좋습니다.

`.env` 파일을 설정한 이후 봇의 구동에 오류가 발생한다면 값을 올바른 형식으로 입력했는지 다시 한 번 살펴봐야 합니다.

## 여러가지 문제 해결하기 (트윅)
봇에 관련된 여러 문제를 해결하기 위해 `트윅(tweaks)` 부분을 설정할 수 있습니다.

### 헤드리스 모드
웹 브라우저 제어는 기본적으로 헤드리스(Headless) 모드로 이루어지지만, 디버그 등을 위해 이 옵션을 비활성화할 수 있습니다.

GUI가 지원되지 않는 서버 등의 환경에서는 이 옵션을 비활성화하면 서버가 제대로 구동되지 않을 수 있습니다.

비활성화하기 위해서는 `false`로 설정합니다.

```Shell
TWEAKS_HEADLESSMODE = false
```

### 서버 환경에서 봇 구동하기 (Local IP WebRTC Anonymization)
vps와 같은 서버 등의 환경에서 다른 플레이어가 방에 접속하지 못하는 문제가 발생할 수 있습니다.

이 경우 이 옵션을 비활성화하면 접속이 가능할 수 있습니다. 비활성화하기 위해서는 `false`로 설정합니다.

```Shell
TWEAKS_WEBRTCANOYM = false
```

### 방의 위치정보 고치기 (GeoLocation)
게임 목록에 표시되는 방의 국가(국기)와 거리가 실제와 다르게 표시된다면 이 옵션을 활성화하여 조정할 수 있습니다.

활성화하기 위해서는 `true`로 설정하며, `CODE`에 국가 코드, `LAT`에 위도, `LON`에 경도를 기입합니다.

위치정보에 대해서는 `구글 맵` 등을 참고하세요.

```Shell
TWEAKS_GEOLOCATIONOVERRIDE = true
TWEAKS_GEOLOCATIONOVERRIDE_CODE = "KR"
TWEAKS_GEOLOCATIONOVERRIDE_LAT = 37.5665
TWEAKS_GEOLOCATIONOVERRIDE_LON = 126.978
```