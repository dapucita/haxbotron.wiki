Language : English, [Korean(한국어)](https://github.com/dapucita/haxbotron/wiki/%EA%B3%A0%EA%B8%89-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

***

# Advanced Steps
If you want to manage your server in advanced steps, refer to this document.

## 🖥️ Separate Servers
- Set `.env` file in `core` and `db` directory

## 💽 Build Servers
### Separate build environment from execution server
If you build Haxbotron at low-spec computer, it may not be smooth. 

In particular, remote server may lack CPU and memory performance for build the application.

In that case, build from your local computer and upload only the build results(`core/out`, `core/public/out`, `db/out`) to the remote server.

### Build each server separately
> [haxbotron/] npm run quick:build

The **Quick Build** command is convenient, but it can take time because it builds both the `Core` server and the `DB` server.

If you need to build only one server, use the 'npm run build' command instead of the **Quick Build** command to build each server individually:

> [haxbotron/core/] npm run build

> [haxbotron/db/] npm run build

## 🚨 Enhance Security
- Set firewall
- Set `.env` file in `core` and `db` directory