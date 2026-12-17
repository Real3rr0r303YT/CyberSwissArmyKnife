# Cyber Swiss Army Knife

Password generator, hashes, encoders, system info and a notepad in one HTML file. Everything runs in your browser: no server, no tracking, no dependencies.

[Open the app](https://real3rr0r303yt.github.io/CyberSwissArmyKnife/) · [License: GPL v3](LICENSE)

| Password generator | Hashes |
|---|---|
| ![Password generator](docs/password.jpg) | ![Hashes](docs/hashes.jpg) |

## Tools

| Tool | What it does |
|---|---|
| Password generator | Uses `crypto.getRandomValues` with rejection sampling, length 6 to 128, choice of character sets, option to drop look-alike characters, entropy in bits. Digits and symbols are tinted so the password is easy to read back |
| Hash and text | MD5, SHA-1, SHA-256 and SHA-512 while you type, Base64 encode and decode (UTF-8 safe), URL encode and decode |
| System info | User agent, screen and viewport, CPU cores, memory, language, time zone, connection, public IP |
| Notepad | Several notes, saved to `localStorage` on every keystroke, export as JSON |

## Privacy

- No telemetry, cookies or external libraries
- Passwords, hashes and notes never leave the device
- The only network request is the public IP lookup at `api.ipify.org`, made when you open the System info tab. Delete `fetchIP()` in `index.html` to remove it

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

The SHA hashes use the Web Crypto API, which needs a secure context (HTTPS or `localhost`). GitHub Pages provides that.

On a phone, open the page and choose "Add to Home screen" in the browser menu.

## Roadmap

- Offline support with a service worker
- JWT decoder
- Hex and binary converter
- QR code generator
- Diceware passphrases
- Light theme

## Contributing

Pull requests are welcome. The project stays a single file with no dependencies.

## Support

[Buy me a coffee](https://buymeacoffee.com/3rr0r303YT)

## License

Copyright (C) 2026 Real3rr0r303YT

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
