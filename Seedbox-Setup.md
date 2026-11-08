# Seedbox Setup (Ultra.cc)

## Prerequisites
1. Install Node.js via the [unofficial language installer](https://docs.ultra.cc/unofficial-language-installers/install-nodejs).
2. Ensure `mediainfo` is on PATH: `mediainfo --version`.

## Install from repo
```bash
mkdir -p ~/apps && cd ~/apps
git clone https://github.com/wildfirebill-arrrs/beats-rename.git
cd beats-rename
npm install --production
```

## Run
```bash
PORT=3000 ROOT_DIR=$HOME node server.js
```
Or use pm2/screen to keep it running.

## Run as a service (screen)
```bash
screen -S beats -dm bash -c 'cd ~/apps/beats-rename && PORT=3000 ROOT_DIR=$HOME node server.js'
```

## Run with pm2
```bash
pm2 start ecosystem.config.js
pm2 save
```

## Update to latest version
```bash
cd ~/apps/beats-rename
git pull
npm install --production
# restart the app
```

## Environment Variables
See [Installation](Installation) and README.