_This manual is written in English._

This document is outdated.

Please refer to latest version! (click [here](https://github.com/dapucita/haxbotron/wiki/Getting-Started))


***


# How to Run

You have to download the source code and build it for run Haxbotron.

We will learn how to build and run in this document.

_Environment in example : Windows 10 64bit_

# Step 1 : Download and Uncompress

![](https://user-images.githubusercontent.com/45658904/100192750-da77f980-2f35-11eb-9c75-1fa417dcf520.PNG)

To download, first go to our [main page](https://github.com/dapucita/haxbotron) and open the `Release` item on the right side menu.

![](https://user-images.githubusercontent.com/45658904/100192791-e95eac00-2f35-11eb-88d1-cf1cba6c2305.PNG)

Then download the compressed file of the version you want and uncompress it to the appropriate location.

You can unzip in any path but I recommend you choose simple name for start the bot quickly.

_Directory path in example : `c:\haxbotron-master`_

# Step 2 : Install Node.js

![](https://user-images.githubusercontent.com/45658904/63106221-58242a00-bfbd-11e9-960d-d88829a73d09.PNG)

Download Node.js LTS(10.x, 14.x and so on) version from [Node.js Website](https://nodejs.org/ko/) and install it.

# Step 3 : Open Command Line and Move Path

![](https://user-images.githubusercontent.com/45658904/63106321-87d33200-bfbd-11e9-8cad-fd1e7465c317.PNG)

Open Command Line(cmd) and command for move the directory path.

> cd c:\haxbotron-master

_If you unzipped it into other drive like D:, E:, you need to move drive path first by D: or E:._

DO NOT CLOSE the Command Line window.

# Step 4 : Install Packages

![](https://user-images.githubusercontent.com/45658904/63106785-953cec00-bfbe-11e9-8d11-0da5c6645981.PNG)

Install packages for launching bot application. Command it.

> npm install

It could takes some times.

DO NOT CLOSE the Command Line window.

# Step 5: Build the Bot
![](https://user-images.githubusercontent.com/45658904/63106958-f2d13880-bfbe-11e9-96b8-ad3d138eeaac.PNG)

It almost done. You need to build the bot application at once. Command it.

> npm run build

DO NOT CLOSE the Command Line window.

# Step 6 : Launch the Bot

![](https://user-images.githubusercontent.com/45658904/63107012-13998e00-bfbf-11e9-9a3e-433b97514731.PNG)

Launch the bot application. Command it.

> npm start

You could see the GUI-based window.

DO NOT CLOSE the Command Line window.

_If you want to launch the bot on the console instead of GUI launcher, you can use [CLI Launcher](https://github.com/dapucita/haxbotron/wiki/How-to-launch-via-CLI)._

# Step 7 : Run

Edit the settings.

![](https://user-images.githubusercontent.com/45658904/63109573-80635700-bfc4-11e9-9692-1ac0a0c68c51.PNG)

Delete password for other players could enter the room without password.

Stay the public checkbox for your room could be seen on the room list.

Input Auth Token for start your own room.

You can get Auth Token from [here](https://www.haxball.com/headlesstoken).

![](https://user-images.githubusercontent.com/45658904/63107595-324c5480-bfc0-11e9-963a-37ec839ac142.PNG)

> Token obtained: "abcdefghijklmnopqrstuvwxyz"

Copy the string without double quotation and paste it.

Click the Run button if you are ready.

You can get the room link in a few seconds, or try it again.

DO NOT CLOSE the Command Line window during operating the room.

