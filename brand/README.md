# brand

The org avatar. `avatar.svg` is the source of truth; `avatar.png` is the file GitHub
actually takes.

**To change the avatar you have to use the browser.** GitHub has no API for it: `PATCH
/orgs/{org}` accepts the name, description and billing fields but not an image, and the
GraphQL schema has no repository- or avatar-pinning mutation either. So: organization
settings, then Profile, then upload `avatar.png`.

To re-render the PNG after editing the SVG (headless Chrome, no extra tooling):

```bash
printf '<!doctype html><meta charset=utf-8><style>html,body{margin:0}img{display:block;width:1000px;height:1000px}</style><img src="avatar.svg">' > /tmp/shot.html
cp avatar.svg /tmp/avatar.svg
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
  --hide-scrollbars --window-size=1000,1000 --screenshot=avatar.png /tmp/shot.html
```

## The mark

An Erlenmeyer flask drawn as one continuous stroke, because the least you can build that
still works is what this place is about. The liquid surface is a waveform, not a straight
line: what gets built here is mostly signal and speech.

Two things were tuned against how it renders small, not against how it looks large:

- The liquid is much darker than the glass. When they were the same value the whole mark
  collapsed into one blue blob at 40px.
- No bubbles. They were tried, and below about 100px they were grey smudges.

Dark tile on purpose, in GitHub's own dark tones, so it sits native on a dark theme and
reads as a deliberate dark stamp on a light one. The tile is full-bleed with square
corners: GitHub rounds org avatars itself, and rounding it here would leave transparent
corners anywhere it does not.
