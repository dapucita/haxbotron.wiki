Language : English, [Korean(한국어)](https://github.com/dapucita/haxbotron/wiki/%5BKorean%5D-%EC%B2%98%EC%9D%8C-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)

***

_This manual is written in English and based on v0.4.0._
# Getting Started
Welcome to start with `Haxbotron`!

You can host a headless `Haxball` game room with `Haxbotron`.

To get started, it takes only three steps: installation, build, and run.

_We will try these steps in `Windows 10 64bit`. You can also try in `Linux`, `OS X`, and so on._

# How to Install
## Step 1. Install Node.js
You have to install `Node.js` first.

_`Node.js` is a `JavaScript` runtime built on `Chrome V8` JavaScript engine._

![0-1](https://user-images.githubusercontent.com/45658904/106989429-800cdc00-67b5-11eb-87ea-1b587694cd92.PNG)

Download `Node.js LTS`(10.x, 14.x and so on) version from [Node.js Website](https://nodejs.org/ko/) and install it.

## Step 2. Download and Uncompress
To download `Haxbotron` source code, first go to our [main page](https://github.com/dapucita/haxbotron) and open the `Release` item on the right side menu.

![0-2](https://user-images.githubusercontent.com/45658904/106989433-8307cc80-67b5-11eb-954c-8e0e7f1b9ab5.PNG)

Then download the compressed file of the version you want and uncompress it to the appropriate location.

You can unzip in any path but I recommend you choose simple name for start the bot quickly.

![0-3](https://user-images.githubusercontent.com/45658904/106989441-869b5380-67b5-11eb-9742-b8d668816410.PNG)

_Directory path in example : `C:\haxbotron`_

## Step 3. Open Command Line and Move Path
![0-4](https://user-images.githubusercontent.com/45658904/106989841-6029e800-67b6-11eb-9f8f-b619f4e5e5ba.PNG)

Open Command Line(cmd) and command for move the directory path.

> cd c:\haxbotron

_If you unzipped it into other drive like D:, E:, you need to move drive path first by D: or E:._

_You can find two important directories in your path: `core` for main Game Server and `db` for DB Server._

## Step 4. Install Packages and Build
You have to install packages for `core` and `db` server, and build them.

Now let's use `Quick Commands` for install and build.

> npm run quick:install

> npm run quick:build

_You'd better to refer [this document](https://github.com/dapucita/haxbotron/wiki/Advanced-Steps) if you have some problems on build step._

## Step 5. Launch Servers
It's time to launch `db` and `core` server. 

Type this command:

> npm run quick:start:db

Open another window and type command:

> npm run quick:start:core

Congratulations! Almost done.

_Do not close these windows when you are running the servers._

## Step 6. Manage Server
You started your servers, but you haven't opened a game room yet.

First, open your web browser and connect to `127.0.0.1:12001` for `Web-based Management System`.

_`Internet Explorer` is not recommended._

![1](https://user-images.githubusercontent.com/45658904/106989446-8733ea00-67b5-11eb-8019-58ae42713545.PNG)

You have to create your own `administrative account`. Click `Installation`.

![2](https://user-images.githubusercontent.com/45658904/106989448-87cc8080-67b5-11eb-8e97-8132eda1c203.PNG)

_`Administrative account` is not ingame superadmin. Do not share `administrative account` with other people._

![3](https://user-images.githubusercontent.com/45658904/106989450-88651700-67b5-11eb-8c22-c7066f284a6e.PNG)

Once the `administrator account` has been created, you will be automatically redirected to the administration page.

Click `Room List` menu to check the rooms' list.

![4](https://user-images.githubusercontent.com/45658904/106989451-88651700-67b5-11eb-9542-fdac067207fe.PNG)

You can open a new room by clicking `Create New Room` on the side menu.

![5](https://user-images.githubusercontent.com/45658904/106989453-88fdad80-67b5-11eb-8267-b78476199679.PNG)

When you open a new room, you need your own `RUID` and `Auth Token`.

`RUID` (Room Unique Identifier) is an identifier that distinguishes each room.

_`RUID` already in use should not be reused._

The 'Auth Token` is necessary to open the room, and the `Haxball Headless Host` issues it.

Click the button next to the textfield to get it issued.

> Token obtained: "`This is Auth Token`"

_Do not reuse `Auth Token` that is already in use. The `Auth Token` expires after a certain period of time, so get it issued again._

You can change other settings to suit your needs. Read the documents on the wiki.

If you have filled the form properly, the room will open well. Check it out!

`Web-based Management System` can be turned on and off freely.

However, if you turn off the 'core' server and 'db' server, the bot will stop, so do not shut it down while using it.

## Next Steps
If you followed those above steps, the servers will be set as the default settings.

Read the following documents to enhance security and set up details.

- [How to Configure Initially](https://github.com/dapucita/haxbotron/wiki/How-to-Configure-Initially)
- [Advanced Steps](https://github.com/dapucita/haxbotron/wiki/Advanced-Steps)
- Detail room configuration
- Add map files
- Translation

