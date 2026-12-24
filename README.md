# Hot Button

A buzzer quiz show for 1 to 8 players, played on a TV with phones as buzzers.

1. Open https://kylemackayross.github.io/hot-button/ on the TV browser and press **Use this screen as the TV**.
2. Everyone else scans the QR code (or goes to the same address and types the 4-letter room code) and picks a name.
3. The first player to join is the captain. They pick a quick show (15 questions) or a full show (21) on their phone and start it.

The host, Rex Royale, reads every question out loud, with his co-host Vivi Velvet beside him. Every show plays six rounds:

- **Warm Up**: everyone answers. Every right answer scores 500.
- **Quick Draw**: the fastest right answer scores 1000, then 750, 500 and 250.
- **Hot Button**: slam the big red buzzer to answer first. Right: +750. Wrong: −250.
- **Melting Points**: points melt away every second. Answer right to bank what's left.
- **Pickpocket**: the fastest right answer steals 300 points from the leader.
- **All In**: bet some or all of your points on one final question.

## How it works

It's a static site, so it runs on GitHub Pages with no server of its own. The TV runs the show and the phones send their answers. They sync through the free public MQTT relay at `broker.hivemq.com`. Everything sent there is encrypted with a key made from the room code, so only people who know the code can read a room. The relay is a free test service with no uptime guarantee.

The TV draws a 3D studio with Rex, Vivi and a cartoon contestant behind each podium. It only loads on the TV, not on phones. If a TV struggles, press **3D: on** to switch to the flat version. Voices come from the browser's text-to-speech; Microsoft Edge's "Natural" voices sound best.

To try several players on one computer, open extra tabs with `?as=2`, `?as=3` and so on at the end of the address.

Hot Button used to live in the `quiz/` folder of [Sketchy](https://github.com/kylemackayross/sketchy); its earlier history is there.

## Credits

- [Three.js](https://threejs.org/) r149, MIT licence, in `vendor/three.min.js` (see `vendor/THREE-LICENSE.txt`).
- [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.18.1, MIT licence, in `vendor/mqtt.min.js` (see `vendor/MQTT-LICENSE.md`).
- qrcode-generator by Kazuhiko Arase, MIT licence, in `vendor/qrcode.js`.
