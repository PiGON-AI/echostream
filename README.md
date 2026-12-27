# EchoStream™

YouTube and Vimeo in a small window inside your editor. Paste a link, press **Play**, and keep it where you like while you work.

EchoStream is part of the EchoTools family and needs **EchoThemes** (installed with it). It's a preview: try it, and tell us what you find.

## Where it works

| Editor | What we know |
|---|---|
| **Antigravity** | Plays. This is where EchoStream has been tried, on Windows and on a Mac. |
| **VS Code** | Does not play: VS Code can't decode the sound and picture these sites send. |
| **Cursor, Windsurf, VSCodium** | EchoStream itself hasn't been tried there yet. |

EchoStream is on **Open VSX**, the extension store those other editors use. Vimeo links are supported but have had less testing than YouTube.

## What plays

- **YouTube:** videos, music, live streams and playlists, from their links. Paid movies and shows, and YouTube TV, don't play. Some owners don't let their videos play outside YouTube.
- **Vimeo:** videos, live events and showcases, from their links.

There is **no sign-in**: you don't see your account or your library. Copy a link from the site and paste it.

## The EchoStream menu

Everything is one click away. Click **▶ EchoStream** in the status bar (or run **EchoStream: Open Menu**). **What is EchoStream?** at the top shows what it plays and how it works.

- **Player:** open it, **Play a link…**, pop it out, open it as a tab, put it on top, or dock it.
- **Your links:** your ten newest, one click to play again, and **Clear your links…**
- **Colors:** opens the EchoThemes menu, so you can choose a theme.
- **Help:** the EchoStream log, Report a problem and Suggest an idea.

![The EchoStream menu](images/echostream-menu.png)

To hide the button, right-click the status bar and untick **EchoStream**. The commands stay in the Command Palette.

## Using it

1. Click **▶ EchoStream** in the status bar and choose **Play a link…**, or open **EchoStream** in the bottom panel, next to Terminal.
2. Paste a link and press **Enter** or **Play**.

Nothing plays until you choose a link.

![A YouTube video playing in EchoStream, with your links beside it](images/echostream-player.png)

- **Your links:** EchoStream remembers your last 50, so you can play one again. **✕** removes one, **Clear** removes all.
- **Fill the window:** only the video, filling EchoStream's space.
- **Full screen:** the same, and your editor window goes full screen. For the video across your whole screen, **Pop out** first.
- **✕ Exit** in the thin bar above the video brings everything back.
- **Pop out** puts the player in its own small window. **Open as a tab** and **Put it on top** move it inside the editor. **Dock** brings it back to the panel. Moving it while something plays starts that link again from the beginning.
- It takes its colors from your color theme.

![EchoStream popped out into its own small window](images/echostream-pop-out.png)

## Privacy

No account, no tracking, no analytics. EchoStream goes online for two things: the YouTube or Vimeo player you asked for, and that video's title. What the sites learn is their own business, the same as in a browser. **Report a problem** and **Suggest an idea** open a form on GitHub in your browser. The full list is in [DISCLOSURES.md](DISCLOSURES.md).

## Help

- **Show the EchoStream log** in the menu shows any problem EchoStream had, with times.
- **Report a problem** and **Suggest an idea** are in the menu too.
- Security or privacy: **milo@echotools.dev**.

## For AI partners

Point your AI coding partner at **AI-PARTNER.md**. There is also an **llms.txt** briefing.

## License

The code is MIT. Milo and the EchoTools characters, their names, looks and artwork are not covered by the MIT license: © 2026 PiGON EVOLUTIVE AI LLC, all rights reserved. See [LICENSE](LICENSE).

EchoStream is part of [EchoTools](https://echotools.dev): EchoVoice is Milo's voice, EchoAvatar his body, EchoMemory his memory, EchoLive his meeting room, EchoThemes his wardrobe, and EchoStream his little screen.

EchoStream™ is a trademark of PiGON EVOLUTIVE AI LLC. YouTube is a trademark of Google LLC and Vimeo of Vimeo.com, Inc.; EchoStream is not affiliated with or endorsed by either.
