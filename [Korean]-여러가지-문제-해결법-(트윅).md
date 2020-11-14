_This manual is written in Korean._
# 여러가지 문제 해결법 (트윅)

봇에 관련된 여러 문제와 설정을 고치기 위한 `Tweaks`(트윅)가 있습니다.

`tweaks.ts`를 텍스트 편집기로 열고 원하는 부분을 수정한 후 `npm run build` 명령어로 다시 빌드하면 적용됩니다.

## 서버 환경에서 봇 구동하기(Local IP WebRTC Anonymization)

vps 등의 서버나 기타 환경에서 봇 운영에 문제가 있다면 이 옵션을 비활성화하여 연결 문제를 해결할 수 있습니다.

`tweaks.ts`를 열고 아래에 해당하는 부분을 찾으세요.

`export const tweaks_WebRTCAnoym: boolean = true;`

아래와 같이 바꿔주면 됩니다.

`export const tweaks_WebRTCAnoym: boolean = false;`

## 방의 위치정보 고치기 (GeoLocation)

방의 국가와 거리가 실제와 다르게 표시된다면 이 옵션을 활성화하여 조정할 수 있습니다.

`tweaks.ts`를 열고 아래에 해당하는 부분을 찾으세요.

```
export const tweaks_geoLocationOverride = {
    patch: false
    ,code: "KR"
    ,lat: 37.5665
    ,lon: 126.978
}
```

아래와 같이 바꿔주면 됩니다.

```
export const tweaks_geoLocationOverride = {
    patch: true
    ,code: "KR"
    ,lat: 37.5665
    ,lon: 126.978
}
```

다른 위치정보를 사용하고 싶다면 `code` `lat` `lon` 항목을 바꿔주면 됩니다.