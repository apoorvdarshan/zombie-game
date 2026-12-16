# Zombie Survival FPS

[Play in your browser](https://zombie-game.apoorvdarshan.com) · [View source](https://github.com/apoorvdarshan/zombie-game)

How many waves can you survive? In this first-person Three.js game, you get five seconds between waves. Keep an eye on the radar and use the break to pick up health and ammo before the next crowd arrives.

Choose **Start Game**, then select **Click to play** to give the game control of your mouse. Use a desktop browser with a keyboard and mouse.

https://github.com/user-attachments/assets/ac1ff468-1634-48f5-9327-cc1fa36014c2

## Controls

| Input | Action |
| --- | --- |
| WASD or arrow keys | Move |
| Mouse | Look around |
| Left click | Fire once with the rifle; hold for automatic fire with the machine gun |
| Right click | Switch weapons |
| Esc | Pause and release the mouse |

## What changes each wave?

The waves keep coming. New types join the mix at these milestones, so you might see a Brute as early as wave 6.

| First possible wave | Zombie | What to expect |
| ---: | --- | --- |
| 1 | Normal | The baseline for speed and health |
| 2 | Runner | Faster, with less health |
| 4 | Tank | Slow, with more health |
| 6 | Brute | A rare, oversized boss |

Walk over a health pack to recover up to **25 HP**. Ammo packs restore up to **60 rounds** to the machine gun, which holds **150**. If you're already full, the corresponding pack stays on the map.

## Run locally

With Git and Python 3 installed:

```bash
git clone https://github.com/apoorvdarshan/zombie-game.git
cd zombie-game
python3 -m http.server 8080 --bind 127.0.0.1
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080). You can also serve the project with VS Code's Live Server extension. Use HTTP or HTTPS because opening `index.html` directly with `file://` can prevent audio from loading.

The game uses WebGL, Web Audio, Pointer Lock and modern JavaScript. Keep an internet connection even when running locally: the page loads Three.js r128 and its helpers from CDNs.

## Credits

The signs on the buildings feature developer Apoorv Darshan's social handles:
[GitHub](https://github.com/apoorvdarshan) · [LinkedIn](https://www.linkedin.com/in/apoorvdarshan/) · [X](https://x.com/apoorvdarshan) · [YouTube](https://www.youtube.com/@apoorvdarshan) · [Instagram](https://www.instagram.com/apoorvxi)

[MIT License](LICENSE) © 2025 Apoorv Darshan
