# Vis3 for React & Next.js

Put the Kavimo Vis3 video player in a React or Next.js app with a single component.

- React 16, 17, 18 and 19, and Next.js (App Router and Pages Router)
- Plays videos and live streams, with the live's chat
- Safe with server-side rendering
- Plays signed, one-time links from the Kavimo API
- Cleans up after itself: when the component unmounts, the player stops downloading and is removed


## Installation

```bash
npm install @kavimo-tehran/vis3-next-react
```

`react` and `react-dom` are peer dependencies: the component uses the ones your app already has.


## Quick start

```jsx
import { Vis3 } from '@kavimo-tehran/vis3-next-react'

export default function App() {
  return <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" />
}
```

- `domainName` is your Kavimo stream domain, without `https://`
- `ID` is the ID of the video. For a live, add `live`: see [Live stream](#live-stream)

To play a signed, one-time link from the API instead, see [One-time link from the API](#one-time-link-from-the-api).


## Examples

### React (Vite, Create React App, …)

```jsx
import { Vis3 } from '@kavimo-tehran/vis3-next-react'

function App() {
  return (
    <div className="App">
      <h1>My course</h1>
      <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" />
    </div>
  )
}

export default App
```

### Next.js — App Router

The player runs in the browser, so use it in a Client Component (a file that starts with `'use client'`):

```jsx
// app/lesson/Player.jsx
'use client'
import { Vis3 } from '@kavimo-tehran/vis3-next-react'

export default function Player({ videoID }) {
  return <Vis3 domainName="stream.domain.com" ID={videoID} />
}
```

Then use that component from any page:

```jsx
// app/lesson/page.jsx
import Player from './Player'

export default function Page() {
  return (
    <main>
      <h1>Lesson 1</h1>
      <Player videoID="xxxxxxxxxxxx" />
    </main>
  )
}
```

### Next.js — Pages Router

```jsx
// pages/index.jsx
import { Vis3 } from '@kavimo-tehran/vis3-next-react'

export default function Home() {
  return <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" />
}
```

### Autoplay

```jsx
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" autoplay={true} />
```

Browsers may block autoplay with sound until the viewer has interacted with the page.

### Start muted

```jsx
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" autoplay={true} mute={true} />
```

The player starts without sound, and the viewer turns it on with the volume button. It works for a live too. The button has to be there: when the volume control, or all the controls, are off in the settings of the video or the live, `mute` has no effect.

### Live stream

Add `live` when `ID` is the ID of a live:

```jsx
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" live />
```

The player shows when the live starts, plays by itself once it is on air, and carries its chat. A few things differ from a video:

- `autoplay` has no effect: a live always plays by itself.
- `get.Duration()` returns `undefined`.
- `Seek`, `Forward` and `Rewind` work only when the live has DVR.
- Don't rely on `OnEnded` for the end of the broadcast.

The chat asks viewers for a name. If the viewer is signed in to your site, name them in `onLoad` and the chat asks nothing:

```jsx
const handleLoad = (media) => {
  media.api.SetViewer({ id: user.id, name: user.name })
}

<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" live onLoad={handleLoad} />
```

To play a live by a signed link, pass it to `url`, without `live`: see [One-time link from the API](#one-time-link-from-the-api).

### Player size

```jsx
// A preset
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" size="portrait" />

// A resolution
<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" size="1280x720" />
```

### Control the player with your own buttons

Keep `media.api` from `onLoad`, then call it whenever you need:

```jsx
'use client'
import { useRef } from 'react'
import { Vis3 } from '@kavimo-tehran/vis3-next-react'

export default function Player() {
  const player = useRef(null)

  return (
    <>
      <Vis3
        domainName="stream.domain.com"
        ID="xxxxxxxxxxxx"
        onLoad={(media) => { player.current = media.api }}
      />

      <button onClick={() => player.current?.actions.Play()}>Play</button>
      <button onClick={() => player.current?.actions.Pause()}>Pause</button>
      <button onClick={() => player.current?.actions.Seek(60)}>Jump to 1:00</button>
    </>
  )
}
```

### Listen to playback events

```jsx
const handleLoad = (media) => {
  const api = media.api

  api.events.OnPlay(() => console.log('Playing'))
  api.events.OnPause(() => console.log('Paused'))
  api.events.OnEnded(() => console.log('Finished'))

  api.events.OnTimeupdate(() => {
    console.log('Now at second', api.get.CurrentTime())
  })
}

<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" onLoad={handleLoad} />
```

### Save the viewer's progress

```jsx
const handleLoad = (media) => {
  const api = media.api

  api.events.OnEnded(() => {
    fetch('/api/progress', {
      method: 'POST',
      body: JSON.stringify({ video: api.get.ID(), done: true }),
    })
  })
}
```

### Show another video

Just change `ID`. The old player is removed and the new one is built:

```jsx
'use client'
import { useState } from 'react'
import { Vis3 } from '@kavimo-tehran/vis3-next-react'

export default function Course() {
  const [videoID, setVideoID] = useState('xxxxxxxxxxxx')

  return (
    <>
      <Vis3 domainName="stream.domain.com" ID={videoID} />
      <button onClick={() => setVideoID('yyyyyyyyyyyy')}>Next lesson</button>
    </>
  )
}
```

### One-time link from the API

Instead of `domainName` and `ID`, give `url` a signed embed link from the Kavimo API: `POST /medias/secure-embeds` (or `/lives/secure-embeds` for a live) returns it in `result.embeds.script.src`. By default it works only once, so a copied link plays nothing. When `url` is set, `domainName` and `ID` are ignored.

Ask for the link on your server, since the request carries your API token, which must never reach the browser:

```js
// app/api/embed-link/route.js (Next.js; any backend works the same way)
export async function POST(request) {
  const { id } = await request.json()
  // Check here that the signed-in viewer may watch this video

  const res = await fetch(`https://${process.env.KAVIMO_API_DOMAIN}/medias/secure-embeds`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.KAVIMO_API_TOKEN}`,
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ id }),
    cache: 'no-store',
  })
  const data = await res.json()

  return Response.json({ url: data.result.embeds.script.src })
}
```

Then fetch a new link each time the player is shown, and pass it to `url`:

```jsx
'use client'
import { useEffect, useState } from 'react'
import { Vis3 } from '@kavimo-tehran/vis3-next-react'

export default function SecurePlayer({ videoID }) {
  const [url, setUrl] = useState(null)

  useEffect(() => {
    let ignore = false
    fetch('/api/embed-link', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ id: videoID }),
    })
      .then((res) => res.json())
      .then((data) => { if (!ignore) setUrl(data.url) })
    return () => { ignore = true }
  }, [videoID])

  if (!url) return null
  return <Vis3 url={url} />
}
```

A one-time link builds the player once. The player is built when `<Vis3 />` mounts, and again whenever `url`, `autoplay`, `mute` or `size` changes, and each build needs a link that has not been used yet:

- Fetch the link in the component that shows the player, as above, so that every mount gets its own. Don't keep it in a store or a cache, or render it into a page that is cached or built ahead of time: whoever comes next would get a used link.
- To change `autoplay`, `mute` or `size`, pass a new `url` with it.
- The link also expires (24 hours by default, set with `--expire-time-link`), so ask for it just before showing the player.

### Watermark (DRM text)

Show the viewer's details over the video, so a screen recording can be traced back. There are two ways.

**In the address (recommended).** Add `drmtext_options` to the link on your server, where you know who the viewer is. The watermark is set before the player loads, and no JavaScript is needed. The value is the options as JSON, encoded in base64, then URL-encoded. In the route of [One-time link from the API](#one-time-link-from-the-api), replace the last line with:

```js
  // The viewer comes from your session, never from the request body
  const viewer = await getViewer(request) // your own code

  const options = {
    text: [viewer.email, viewer.phone],
    time: 4,
    color: '#FFFFFF',
    fontSize: '15px',
    opacity: 0.4,
  }
  const drmtext = encodeURIComponent(Buffer.from(JSON.stringify(options)).toString('base64'))

  return Response.json({ url: `${data.result.embeds.script.src}?drmtext_options=${drmtext}` })
```

The component stays `<Vis3 url={url} />`, and adds its own parameters after `drmtext_options`.

- `Buffer` encodes the text as UTF-8, so a watermark in any language, Persian too, shows correctly. Don't use `btoa()` on its own: it fails on non-Latin text.
- When the address has `drmtext_options`, the address wins: `api.DRMText()` is ignored and returns `false`.
- This works without a signed link too: `url` can be the plain embed address, e.g. `https://stream.domain.com/xxxxxxxxxxxx/embed?drmtext_options=...`.

**With the player API.** Call `api.DRMText()` once, in `onLoad`:

```jsx
const handleLoad = (media) => {
  media.api.DRMText({
    text: ['user@example.com', '09123456789'],
    time: '2.5',        // seconds between moves (optional)
    color: '#FFFFFF',   // (optional)
    fontSize: '13px',   // px or % (optional)
    fontStyle: 'bold',  // normal, bold or italic (optional)
    fontName: 'arial',  // (optional)
    opacity: '0.4',     // (optional)
  })
}
```

- The watermark is written once. The first call sets it and returns `true`. Any later call, from your code or from anything else on the page, is ignored and returns `false`.
- To show another watermark, for example after another user signs in, rebuild the player with a new `key`.


## Props

| Prop         | Type     | Required     | Description                                                  |
| ------------ | -------- | ------------ | ------------------------------------------------------------ |
| `domainName` | string   | Unless `url` | Your stream domain, e.g. `stream.domain.com`                 |
| `ID`         | string   | Unless `url` | The video ID. Change it to show another video                |
| `live`       | boolean  | No           | Set it when `ID` is the ID of a live. Not needed with `url`. See [Live stream](#live-stream) |
| `url`        | string   | No           | An embed address to load instead of the one built from `domainName` and `ID`, usually a signed link from the API (`script.src`). It may carry its own parameters, such as `drmtext_options`. See [One-time link from the API](#one-time-link-from-the-api) |
| `onLoad`     | function | No           | Called once the player is ready, with the `media` object     |
| `autoplay`   | boolean  | No           | Start playing as soon as the player is ready                 |
| `mute`       | boolean  | No           | Start without sound. See [Start muted](#start-muted)         |
| `size`       | string   | No           | A preset like `"portrait"` or a resolution like `"1280x720"` |


## The `media` object

`onLoad` receives `media`. Everything you can do with the player is on `media.api`.

### `api.get`: read information

| Method              | Returns                            |
| ------------------- | ---------------------------------- |
| `get.ID()`          | The video ID                       |
| `get.Title()`       | The video title                    |
| `get.Duration()`    | Length, in seconds                 |
| `get.CurrentTime()` | Current position, in seconds       |

### `api.is`: check the state

| Method            | Returns                    |
| ----------------- | -------------------------- |
| `is.Play()`       | `true` while playing       |
| `is.Pause()`      | `true` while paused        |
| `is.Mute()`       | `true` while muted         |
| `is.Fullscreen()` | `true` while in fullscreen |

### `api.actions`: control playback

| Method                        | Does                                               |
| ----------------------------- | -------------------------------------------------- |
| `actions.Play()`              | Plays                                              |
| `actions.Pause()`             | Pauses                                             |
| `actions.Seek(seconds)`       | Jumps to a position                                |
| `actions.Forward(seconds)`    | Goes forward (5 seconds if you leave it out)       |
| `actions.Rewind(seconds)`     | Goes back (5 seconds if you leave it out)          |
| `actions.Destroy()`           | Removes the player and stops all its downloads     |

You don't need `Destroy()` with `<Vis3 />`: unmounting the component already does it.

### `api.events`: listen to playback

| Method                    | Your function runs when…                        |
| ------------------------- | ----------------------------------------------- |
| `events.OnPlay(fn)`       | Playback starts or resumes                      |
| `events.OnPause(fn)`      | Playback pauses                                 |
| `events.OnEnded(fn)`      | The video reaches the end                       |
| `events.OnTimeupdate(fn)` | The position changes; read `get.CurrentTime()`  |

### `api.SetViewer({ id, name })`: name the viewer in a live's chat

The chat writes under this name and asks none. Only the first valid call counts: it returns `true`, any later one `false`. For another viewer, rebuild the player with a new `key`.

### `api.DRMText(options)`: watermark

| Option      | Example                       | Description                         |
| ----------- | ----------------------------- | ----------------------------------- |
| `text`      | `['user@example.com']`        | Lines of text to show (required)    |
| `time`      | `'2.5'`                       | Seconds between moves               |
| `color`     | `'#FFFFFF'`                   | Text color                          |
| `fontSize`  | `'13px'`                      | Size in px or %                     |
| `fontStyle` | `'bold'`                      | `normal`, `bold` or `italic`        |
| `fontName`  | `'arial'`                     | Font family                         |
| `opacity`   | `'0.4'`                       | From `0` to `1`                     |


## Good to know

- **Unmounting** removes the player: it stops downloading and leaves nothing behind. No cleanup code is needed.
- **Server-side rendering**: the server renders an empty `<div>`, and the player is built in the browser.
- **Taken out of the page without unmounting** (its element is removed from the document and later put back): a video stops downloading while it is out and carries on when it comes back. A live goes on downloading: unmount it instead.


## Troubleshooting

| Problem                                                    | Fix                                                                   |
| ---------------------------------------------------------- | --------------------------------------------------------------------- |
| Nothing shows up                                           | Check `domainName` (no `https://`, no trailing `/`) and `ID`; for a live, add `live` |
| Nothing shows up with `url`                                | The link was used already or has expired: get a new one for each build of the player. Pass `script.src`, not `script.tag` |
| Next.js: *"useState only works in Client Components"*      | Use `<Vis3 />` in a file that starts with `'use client'`              |
| Autoplay doesn't start                                     | The browser blocked it; it plays once the viewer clicks play         |
