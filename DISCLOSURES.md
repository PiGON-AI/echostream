# Disclosures

Everything EchoStream does that touches the network or your computer.

## Network

| What | When | Where to | What they learn |
|---|---|---|---|
| The video player, the site's own embedded one | When you press Play, choose a saved link, or move the player (it starts the latest link again) | `youtube.com` or `vimeo.com`, and whatever those players load | What any embedded player learns: your IP address, what you watch, and their own cookies and tracking, under their privacy policies |
| The video's title | The first time you play a link | `youtube.com/oembed` or `vimeo.com/api/oembed.json` | The link you played |
| Report a problem, Suggest an idea | Only when you run them | A form on `github.com/PiGON-AI/echotools`, in your browser | EchoStream's version, your editor and operating system (they're in the address, pre-filled). What you write is sent only when you press Submit |

A Twitch link isn't played: EchoStream opens it in your browser.

EchoStream sends nothing to PiGON AI.

## On your computer

- **A small page server** that answers only your own computer (`127.0.0.1`), on a random port, while the editor is open. YouTube's player needs to sit inside a real web page. It serves the player page and your link list; reading or changing the list needs a key made fresh each time it starts.
- **Your last 50 links** and their titles, kept in the editor's storage for EchoStream. Remove one with ✕, or all with **Clear**.
- It never reads your code or your files, and it changes no settings. **Full screen** asks the editor to go full screen, and **Pop out** asks it to move the player to its own window, keep it on top and compact.
