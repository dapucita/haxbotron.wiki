Language : English, [Korean(한국어)](https://github.com/dapucita/haxbotron/wiki/%5BKorean%5D-%EC%B2%98%EC%9D%8C-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)

***

_This manual is written in English and based on v0.3.4._
# Getting Started
Welcome to start with `Haxbotron`!

You can host a headless `Haxball` game room with `Haxbotron`.

To get started, it takes only three steps: installation, build, and run.

_We will try these steps in `Windows 10 64bit`. You can also try in `Linux`, `OS X`, and so on._

# How to Install
## Step 1. Install Node.js
You have to install `Node.js` first.

_`Node.js` is a `JavaScript` runtime built on `Chrome V8` JavaScript engine._

![](https://user-images.githubusercontent.com/45658904/63106221-58242a00-bfbd-11e9-960d-d88829a73d09.PNG)

Download `Node.js LTS`(10.x, 14.x and so on) version from [Node.js Website](https://nodejs.org/ko/) and install it.

## Step 2. Download and Uncompress
To download `Haxbotron` source code, first go to our [main page](https://github.com/dapucita/haxbotron) and open the `Release` item on the right side menu.

![](https://user-images.githubusercontent.com/45658904/100192791-e95eac00-2f35-11eb-88d1-cf1cba6c2305.PNG)

Then download the compressed file of the version you want and uncompress it to the appropriate location.

You can unzip in any path but I recommend you choose simple name for start the bot quickly.

_Directory path in example : `c:\haxbotron-master`_

## Step 3. Open Command Line and Move Path
![](https://user-images.githubusercontent.com/45658904/63106321-87d33200-bfbd-11e9-8cad-fd1e7465c317.PNG)

Open Command Line(cmd) and command for move the directory path.

> cd c:\haxbotron-master

_If you unzipped it into other drive like D:, E:, you need to move drive path first by D: or E:._

You can find two important directories in your path: `core` for main Game Server and `db` for DB Server.

## Step 4. Install Packages and Build
You have to install packages for `core` and `db` server, and build them.

First, go to the `core` directory and install the necessary packages.

You can build `core` after install those packages.

> cd core

> npm install

> npm run build

After that, move the path again and install the necessary packages for `db`.

You can build `db` after install those packages.

> cd ..

> cd db

> npm install

> npm run build

## Step 5. Launch Servers
You are in the `db` directory now. It's time to launch `db` and `core` server.

First, let's start `db` server.

> npm start

Now your `db` server has started.

It's not over yet. You have to launch `core` server. That server is main game server.

> cd ..

> cd core

> npm start

Congratulations! The `core` server has also started. You can see that the GUI launcher has run.

_If you want to launch the bot on the console instead of GUI launcher, you can use [CLI Launcher](https://github.com/dapucita/haxbotron/wiki/How-to-launch-via-CLI)._

## Step 6. Startup Settings
You started your servers, but you haven't opened a game room yet.

You need to obtain `Headless Token` for to be authorized to host your room.

You can get the token from [here](https://www.haxball.com/headlesstoken).

![](https://user-images.githubusercontent.com/45658904/63107595-324c5480-bfc0-11e9-963a-37ec839ac142.PNG)

> Token obtained: "abcdefghijklmnopqrstuvwxyz"

Copy the string without double quotation and paste it into the input box.

![](https://user-images.githubusercontent.com/45658904/63109573-80635700-bfc4-11e9-9692-1ac0a0c68c51.PNG)

Delete password for other players could enter the room without password.

Stay the public checkbox for your room could be seen on the room list.

Click the Run button if you are ready.

You can get the room link in a few seconds, or try it again.

DO NOT CLOSE the Command Line window during operating the room.

