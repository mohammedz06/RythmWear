# RythmWear

RythmWear is a lightweight browser demo for glove-triggered audio playback.

## Features

- WebSocket input parsing for:
  - `F1:1` ... `F5:1` / `F*:0`
  - `BTN:1` / `BTN:0`
  - `RAW:v1,v2,v3,v4,v5,btn`
  - `BASE:b1,b2,b3,b4,b5`
- Immediate playback on `F*:1` using Web Audio API buffers
- Presets:
  - Drum kit (`kick/snare/hihat/clap/tom`)
  - Piano (`piano-c4` to `piano-a4`)
  - Custom (upload one sample per finger)
- Tabs:
  - Home
  - Presets
  - Upload Samples
  - Calibration
  - Settings
- Connection status, live RAW display, baseline + delta display
- Auto-reconnect support

## Local Development

```bash
npm install
npm run dev
```

## Build Frontend

```bash
npm run build
```

## Run Node Server (HTTP + WS on port 3000)

```bash
npm start
```

`server.js` serves static files from `./public` by default, with fallback to `./dist`.

## Raspberry Pi Deployment

1. Build locally:

```bash
npm run build
```

2. Copy build output to Pi public folder:

```bash
scp -r dist/* pi@10.69.59.117:~/gyro_web/public/
```

3. On the Pi, restart Node server:

```bash
cd ~/gyro_web
pm2 restart all
```

Or if running directly:

```bash
node server.js
```

## ESP32 / WS Integration

- ESP32 connects to: `ws://10.69.59.117:3000/`
- Frontend also connects to the same host over WS.
- `server.js` broadcasts any incoming WS message to all connected clients.

## Optional Real Sample Files

The app has generated fallback sounds built in.  
To use real files, place these in `public/samples/`:

- `kick.wav`
- `snare.wav`
- `hihat.wav`
- `clap.wav`
- `tom.wav`
- `piano-c4.wav`
- `piano-d4.wav`
- `piano-e4.wav`
- `piano-g4.wav`
- `piano-a4.wav`

If present, these override generated defaults automatically.

## Running Without Hardware (ESP32 Simulator)

Use the simulator to mimic ESP32 glove traffic and test the full WebSocket flow without physical hardware.

```bash
npm install ws
node simulate_esp.js
```

The simulator connects to `ws://127.0.0.1:3000/`, sends glove identity + baseline, streams RAW values with noise, emits pitch JSON, triggers finger ON/OFF events, and toggles BTN periodically.
