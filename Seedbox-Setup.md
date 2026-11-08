# Seedbox Setup (Ultra.cc)

1. Install Node.js via the [unofficial language installer](https://docs.ultra.cc/unofficial-language-installers/install-nodejs).
2. Ensure `mediainfo` is on PATH: `mediainfo --version`.
3. Upload this folder to your slot (e.g. `~/apps/beats-rename`).
4. `cd ~/apps/beats-rename && npm install --production`
5. Run: `PORT=3000 ROOT_DIR=$HOME node server.js` (or use pm2/screen).
6. Access via your slot's reverse proxy / port.

## Run as a service (screen)
```bash
screen -S beats -dm bash -c 'cd ~/apps/beats-rename && PORT=3000 ROOT_DIR=$HOME node server.js'
```

## Run with pm2
```bash
pm2 start ecosystem.config.js
pm2 save
```

## Environment Variables
See [Installation](Installation) and README.