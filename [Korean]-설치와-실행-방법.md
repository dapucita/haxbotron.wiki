_This manual is written in Korean._

이 문서는 구 버전용 문서입니다.

최신 문서를 보려면 [여기](https://github.com/dapucita/haxbotron/wiki/%5BKorean%5D-%EC%B2%98%EC%9D%8C-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)로 가주세요.

***


# 설치와 실행 방법

공개된 릴리즈 버전이나 원본 소스코드를 다운로드한 후 빌드하면 Haxbotron을 실행할 수 있습니다.

이 문서에서는 릴리즈 버전을 다운로드하여 빌드하는 방법을 소개합니다.

윈도우10 64비트를 사용한다고 가정하며 사용자 환경에 따라 대동소이할 수 있습니다.

# 1단계 : 봇 파일 다운로드 및 압축해제

![](https://user-images.githubusercontent.com/45658904/100192750-da77f980-2f35-11eb-9c75-1fa417dcf520.PNG)

다운로드하기 위해 먼저 [메인 화면](https://github.com/dapucita/haxbotron)에 가서 우측 메뉴의 `Releases` 항목을 여세요.

![](https://user-images.githubusercontent.com/45658904/100192791-e95eac00-2f35-11eb-88d1-cf1cba6c2305.PNG)

원하는 버전의 압축파일을 다운로드해서 적당한 위치에 압축해제 합니다.

이 문서에서 설명할때는 `C:\haxbotron-master` 에 압축해제한 것으로 칩니다.

압축해제한 폴더의 경로는 임의로 바꿔도 괜찮지만 나중에 봇 실행에 불편함이 없게 간결한 이름을 사용할 것을 추천합니다.

# 2단계 : node.js 설치

![](https://user-images.githubusercontent.com/45658904/63106221-58242a00-bfbd-11e9-960d-d88829a73d09.PNG)

[Node.js 홈페이지](https://nodejs.org/ko/)에 접속하여 LTS 버전(10.x, 14.x 등)을 다운로드하고 설치합니다.

# 3단계 : 명령 프롬프트(cmd) 실행 및 경로이동

![](https://user-images.githubusercontent.com/45658904/63106321-87d33200-bfbd-11e9-8cad-fd1e7465c317.PNG)

명령 프롬프트(cmd)를 켠 후 명령어를 입력해 압축해제한 폴더로 경로이동합니다.

> cd c:\haxbotron-master

_만약 C드라이브 대신 D, E와 같은 다른 드라이브에 압축해제하였다면 cd 명령어를 사용하기 전에, D: 혹은 E: 와 같은 방식으로 먼저 경로이동을 하여야 합니다._

아직 명령 프롬프트 창을 닫지 마세요.

# 4단계 : 필수 파일 설치

![](https://user-images.githubusercontent.com/45658904/63106785-953cec00-bfbe-11e9-8d11-0da5c6645981.PNG)

봇 구동을 위해 꼭 필요한 파일들을 설치합니다.

명령 프롬프트 창에 설치 명령어를 입력합니다.

> npm install

설치에는 다소 시간이 걸릴 수 있습니다.

아직 명령 프롬프트 창을 닫지 마세요.

# 5단계 : 봇 빌드

![](https://user-images.githubusercontent.com/45658904/63106958-f2d13880-bfbe-11e9-96b8-ad3d138eeaac.PNG)

거의 다 됐습니다. 봇을 실행하기 위해선 한 번은 빌드를 해야합니다.

명령 프롬프트 창에 빌드 명령어를 입력합니다.

> npm run build

아직 명령 프롬프트 창을 닫지 마세요.

# 6단계 : 봇 런처 실행

![](https://user-images.githubusercontent.com/45658904/63107012-13998e00-bfbf-11e9-9a3e-433b97514731.PNG)

이제 런처를 실행한 후 열고싶은 방의 정보를 입력하기만 하면 됩니다.

명령 프롬프트 창에 실행 명령어를 입력합니다.

> npm start

정상적으로 실행됐다면 런처 화면이 나타날 것입니다.

아직 명령 프롬프트 창을 닫지 마세요.

_GUI 런처 대신 콘솔 창에서 실행하려면 [CLI 런처를 사용](https://github.com/dapucita/haxbotron/wiki/How-to-launch-via-CLI) 해야 합니다._

# 7단계 : 봇 설정 및 시작

봇 런처에서 열고싶은 방의 정보를 입력합니다.

![](https://user-images.githubusercontent.com/45658904/63107405-dd104300-bfbf-11e9-9468-65d7a94af810.PNG)

비밀번호(Password)를 지워야 다른 사람들이 비밀번호 없이 들어올 수 있습니다.

Public을 체크한 상태로 두어야 방 목록에 나타납니다.

Auth Token에 인증키를 입력해줘야 봇 방을 열 수 있습니다.

인증키는 [여기서](https://www.haxball.com/headlesstoken) 얻을 수 있습니다.

![](https://user-images.githubusercontent.com/45658904/63107595-324c5480-bfc0-11e9-963a-37ec839ac142.PNG)

> Token obtained: "abcdefghijklmnopqrstuvwxyz"

위와 같이 인증키가 나오면 쌍따옴표를 빼고 문자와 숫자로 이루어진 부분만 복사하면 됩니다.

인증키를 입력한 후 런처의 RUN 버튼을 클릭하면 봇 방이 실행됩니다.

정상적으로 됐다면 잠시 후에 봇 방의 링크가 생성됩니다. 잘 되지 않는다면 다시 시도해보세요.

봇 방을 운영중에 명령 프롬프트 창을 닫아서는 안됩니다.

