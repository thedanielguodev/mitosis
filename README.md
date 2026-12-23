# Mitosis: Cell Division

An interactive lesson on the phases of mitosis. It runs in a browser, on a phone, or in a VR headset with hand controllers.

**[Open the lesson](https://danielvr.vercel.app)**

You step through five phases, click any part of the cell for a short explanation, and finish with a five-question quiz. The DNA helix, mitochondria and ATP particles are written directly in Three.js instead of imported as models, and all sound is synthesized with the Web Audio API.

## Run it

It is one static HTML file with no build step.

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. A-Frame, aframe-extras and the Inter font load from CDNs, so the first visit needs an internet connection.

## Controls

| Action | Browser or phone | Headset |
|:--|:--|:--|
| Change phase | Buttons or dots along the bottom | Point and trigger |
| Inspect a part | Click or tap it | Laser pointer, or hold your gaze on it |
| Look around | Drag, or use the pad at top right | Turn your head |

"Quiz" and "learning goal" in the top bar reopen at any time. A progress bar counts the parts you have found and is remembered between visits.

## How it is built

- **Scene:** A-Frame, with custom Three.js geometry. The helix follows a custom curve class.
- **Input:** the gaze cursor switches to dwell-to-click when no hand controller is present.
- **State:** progress is saved in the browser. Nothing is sent to a server.

## Limitations

- There are no automated tests.
- Everything lives in a single file of about 1,500 lines.

## Credits and license

Code is released under the [MIT License](LICENSE). The background sky, `hi.jpg`, is not covered by it. It is a resized copy of [The Milky Way panorama](https://www.eso.org/public/images/eso0932a/) (credit: ESO/S. Brunier).
