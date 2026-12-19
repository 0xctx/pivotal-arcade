# 👾 Pivotal Arcade: ask for a game in an issue, an AI builds it

[![Made with Pivotal](https://img.shields.io/badge/made%20with-Pivotal-7c5cff)](https://github.com/0xctx/pivotal)

[**➡️ Use this template**](https://github.com/0xctx/pivotal-arcade/generate): your own copy, running in minutes.

**Ask for any game in a GitHub issue: neon arcade, 8-bit, Game Boy, BBS door, 3D racer. An AI builds it. It goes
live with your name on it.**

[**Play the demo arcade**](https://0xctx.github.io/pivotal-arcade/) · [**Request a game**](../../issues/new?template=new-game.yml)

Each game here is asked for by someone in an issue and built by an AI agent running on
[Pivotal](https://github.com/0xctx/pivotal), on free GitHub Actions minutes. The person who asked picks the style,
the engine, the model and a twist, so the same idea comes out different for everyone. Each game credits its
requester, links to their GitHub profile and the issue, and has a button to share your score and one to remix it.

Three hand-made demos show the range:

| Game | Style | Engine | What it shows |
|---|---|---|---|
| **Starhop** | neon | the kit | One button: orbit, leap, chain a combo before your planet goes supernova |
| **Crypt Door** | ansi | the kit | A BBS door game in 80x25 ANSI text: turn-based crypt crawling |
| **Hyperlane** | synthwave | three.js | A 3D racer down a grid road toward a striped sun |

Made your copy? Jump to [🚀 Run your own arcade](#-run-your-own-arcade-owner-all-in-the-browser).

> 💡 **New to Pivotal?** This repo runs itself. One file, [`pivotal.toml`](pivotal.toml), lists the jobs; one GitHub Actions workflow runs them on a schedule, on issues and on merges, each in a sealed container. No server, no database, free on public repos. [⭐ Star Pivotal](https://github.com/0xctx/pivotal) to find it again.

## 🎮 Request a game (anyone)

1. Open [the request form](../../issues/new?template=new-game.yml).
2. Describe the game in two or three sentences, and pick:
   - **Style**: neon, synthwave, pixel, gameboy, vector, ansi (BBS door), terminal, paper, pastel, minimal,
     lowpoly (3D), or surprise me.
   - **Engine**: the kit (tiny, loads instantly), Phaser (2D physics), Kaplay (playful 2D), LittleJS (fast 2D) or
     three.js (3D). Or let the AI pick.
   - **Model**: `artist` (polished), `speedy` (punchy) or `wild` (surprising).
   - **Twist**: one rule that makes it yours, such as "gravity flips every 10 seconds".
3. Wait for the owner to approve it. A pull request that names you appears, then your game in the gallery.

Example request: *"A snake that is a train and picks up passengers at stations. Style: pixel. Engine: kit. Model:
wild. Twist: every 5 passengers the tracks flip."* The gallery's **Start from an idea** buttons open the form with
an idea filled in.

To remix a game, press **Remix** on its card: the form opens filled in with the original. After a round, **Share**
posts your score with the game's link.

## 🏆 Vote, and see which model builds the best games

React 👍 (or ❤️ 🎉 🚀) on a game's request issue to vote for it; every game page links there. Once a day the `votes` job
counts the reactions (👎 counts against) and the gallery shows the most-loved games and a table of which model list
(`artist`, `speedy`, `wild`) earns the most votes per game. It reads GitHub's public API and needs no key.

## 🚀 Run your own arcade (owner, all in the browser)

1. **Use this template** (top right) to make your copy. Keep it public: Actions minutes are free for public repos.
2. Settings > Pages > Source: **GitHub Actions**.
3. **Actions** > **pivotal** > **Run workflow**, type the job name in **Job to run now**, then the green **Run workflow** button: job `gallery`. The demo arcade goes live at `https://<you>.github.io/<repo>/`, with its three demo games.
   Point the link at the top of this README to it.
4. Settings > Secrets and variables > Actions: add `GEMINI_API_KEY` (aistudio.google.com/apikey). Games are long:
   Cloudflare Workers AI's GLM-4.7-Flash builds first when `CLOUDFLARE_AI_API_KEY` and `CLOUDFLARE_ACCOUNT_ID` are set,
   then Gemini, and Gemini reviews. `GROQ_API_KEY` (console.groq.com) is optional: with it, `wild` tries Groq first,
   whose free per-minute token limit is too small for a whole game, so that run stops with a note (HTTP 413,
   [free tiers](https://github.com/0xctx/pivotal/blob/main/docs/omniroute.md#-free-tiers)). Without it, `wild` builds
   with Gemini. ([📛 Every model you can use](https://github.com/0xctx/pivotal/blob/main/docs/models.md))
5. Settings > Actions > General > Workflow permissions: tick **Allow GitHub Actions to create and approve pull
   requests** (agents open their games as pull requests).
6. Approve a request by commenting **`/pivotal game`** on it. (For your own requests, adding the `build` label also
   works. A label never starts a build on someone else's issue: that is a Pivotal safety rule, so a comment is the
   approval.) When the agent is done, a pull request with the game appears. Each box stops after its `timeout` (45 minutes),
   for up to 3 rounds. Merge it, and the gallery rebuilds on its own. Each week the `remix` job also opens one remix
   pull request by itself; delete `[jobs.remix]` from `pivotal.toml` if you do not want it.

## 🔐 How it is kept safe

- Only you start builds: a request runs only when someone with write access comments `/pivotal game` (or labels
  their own issue `build`). If the requester edits the issue after your comment, the build stops and asks you to
  read it again. A request from anyone else never merges on its own.
- The agent runs in a container with no keys and no internet, and may only add files under `games/`.
- A game is `game.json` (title, credit, style, engine, model, twist), `game.js` and an optional `cover.svg`. It runs
  in a sandboxed frame with no same origin: it cannot reach the page, storage or the network, and the page's
  Content-Security-Policy keeps the frame on this site. `arcade/check.py` refuses a game that names the page, the
  network, storage or globals, and a cover that is anything but a drawing.
- Engines come only from npm at the versions in `arcade/engines.json`, and the gallery serves a file only when its
  sha256 matches the pin. A game whose engine does not match is left out of the build.
- A reviewer model reads every game before the pull request (another maker's when the Cloudflare secrets are set); you
  merge it. Games are code, so they never merge
  without you.

## 🎨 How the request steers the build

| Form field | What it changes |
|---|---|
| Style | The palette family, fonts, glow and scanlines in `arcade/kit.js`, and how the agent draws. |
| Engine | What `game.js` is built with: the kit, or a pinned engine the gallery loads before it. |
| Model | Which `[models]` list builds the game (`choose` in `pivotal.toml`). Only these names are accepted; anything else uses the default. |
| Issue number and login | Seed the colours, the music and the game's randomness, so two requests for the same idea differ. |
| Twist, Difficulty | Read by the agent as part of the request (`skills/game-maker/SKILL.md`). |
| Remix of | The agent starts from that game. |

## 📁 What is in here

| Path | What it is |
|---|---|
| `pivotal.toml` | The jobs: `game` (issue to game), `votes` (counts votes daily), `gallery` (the site), `remix` (a weekly remix) |
| `.github/ISSUE_TEMPLATE/new-game.yml` | The request form |
| `skills/game-maker/SKILL.md` | How the agent builds a game, in every style and engine |
| `arcade/kit.js` | The runtime every game runs on: styles, controls and touch, particles, shake, sound, music, text mode, score and sharing |
| `arcade/engines.json` | The engines a game may use, each pinned to an npm version and sha256 |
| `arcade/check.py`, `arcade/build.py` | The check and the gallery builder |
| `arcade/page.js` | The game page's script: keyboard focus and the share button |
| `arcade/votes.py`, `data/votes.json` | The vote counter and its daily count |
| `games/` | One folder per game |

Every name in `[models]` is in the pinned router's [model list](https://github.com/0xctx/pivotal/blob/main/docs/models.md).
When one is out of quota, the list moves to the next; a request too
large for a provider (HTTP 413) ends the run with advice instead. Free tiers have limits; read
each provider's page.

## 🩹 If something does not work

- Open the pinned issue **🧭 Pivotal inbox**: what to set up (each with the link that fixes it), what is failing,
  what waits on you, and what is healthy. To check the setup again, run job `doctor`.
- Every run is under **Actions** > **pivotal**. Open the newest one: its summary lists each job, its status and why.
- **"needs setup: add the secret …"**: add that secret under **Settings** > **Secrets and variables** > **Actions**,
  then run the job again.
- **An agent finished but no pull request appeared**: tick **Settings** > **Actions** > **General** > **Allow GitHub
  Actions to create and approve pull requests**.
- **Hear about it right away**: add the secret `PIVOTAL_WEBHOOK`, an [ntfy](https://ntfy.sh) topic URL for phone
  alerts (free, no account) or a Slack or Discord webhook
  ([how](https://github.com/0xctx/pivotal/blob/main/docs/guide.md#-settings-you-will-use)).
- More fixes: [🩹 When things go wrong](https://github.com/0xctx/pivotal/blob/main/docs/guide.md#-when-things-go-wrong).

## 🌟 Show it off

Add the topic `made-with-pivotal` to this repo (About, the gear icon, > Topics) and it is listed in
[✨ awesome-pivotal](https://github.com/0xctx/awesome-pivotal) on its next daily run (GitHub may start it late). Badge for your README:

```markdown
[![Made with Pivotal](https://img.shields.io/badge/made%20with-Pivotal-7c5cff)](https://github.com/0xctx/pivotal)
```

## 📚 Learn more

[🚀 Guide](https://github.com/0xctx/pivotal/blob/main/docs/guide.md) ·
[📖 Every key in pivotal.toml](PIVOTAL.md) ·
[🤖 Models](https://github.com/0xctx/pivotal/blob/main/docs/omniroute.md) ·
[🔐 Security](https://github.com/0xctx/pivotal/blob/main/docs/security.md) ·
[🧩 More templates](https://github.com/0xctx/awesome-pivotal#templates)

Runs on [⚡ Pivotal](https://github.com/0xctx/pivotal): your GitHub repo, on autopilot. If this template helped, [⭐ star Pivotal](https://github.com/0xctx/pivotal) so others find it. [MIT licensed](LICENSE).
