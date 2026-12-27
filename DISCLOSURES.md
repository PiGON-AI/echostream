# Disclosures

Everything EchoStream does that touches the network or your computer, in **this release as shipped**. If you find this page and the code in disagreement, that's a bug: [tell us](https://github.com/PiGON-AI/echotools/issues/new?template=bug.yml&product=EchoStream).

## Network

| What | When | Where to | What they learn |
|---|---|---|---|
| The video player, the site's own embedded one | When you press Play, choose a saved link, or move the player while something plays (it starts the latest link again) | `youtube.com` or `vimeo.com`, and whatever those players load | What any embedded player learns: your IP address, what you watch, and their own cookies and tracking, under their privacy policies |
| The video's title | The first time you play a link, and again later if no title came back | `youtube.com/oembed` or `vimeo.com/api/oembed.json` | The link you played |
| Report a problem, Suggest an idea | Only when you run them | A form on `github.com/PiGON-AI/echotools`, in your browser | EchoStream's version, your editor and operating system (they're in the address, pre-filled). What you write is sent only when you press Submit |

A Twitch link isn't played. Pasted in the player, it opens in your browser.

EchoStream sends nothing to PiGON AI.

## On your computer

- **A small page server** that answers only your own computer (`127.0.0.1`), on a random port, from the first time the player opens until the editor closes. YouTube's player needs to sit inside a real web page. It serves the player page and your link list; reading or changing the list needs a key made fresh each time it starts.
- **Your last 50 links** and their titles, kept in the editor's storage for EchoStream. Remove one with ✕, or all with **Clear**, in the player or the menu.
- **EchoStream's log:** when the player started and the problems EchoStream noticed, with times. It doesn't list the links you play. It's kept in the editor's own log folder.
- It never reads your code or your files, and it changes no settings. **Full screen** asks the editor to go full screen, and **Pop out** asks it to move the player to its own window, keep it on top and compact.

## Good to know

- **VS Code can't play these sites:** it can't decode the sound and picture they send.
- **EchoStream needs EchoThemes**, which needs EchoAvatar. They come with it, and each has its own disclosures.

## Affiliation

EchoStream is an independent project by PiGON EVOLUTIVE AI LLC. It is not affiliated with, sponsored by or endorsed by YouTube, Google, Vimeo or any editor maker. Product names are used only to say what it works with.
