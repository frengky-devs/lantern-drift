# Lantern Drift

**[Play it in your browser](https://frengky-devs.github.io/lantern-drift/)**

A small deep-sea browser game. You are an anglerfish, and your lure is the only light down there.
It fades as you sink, so eat glowing plankton to keep it burning and stay clear of the jellyfish.

![A dive in progress: the fish in its pool of light, with plankton around it and jellyfish below](screenshot.jpg)

## Play

Use the link above, or download `index.html` and open it. There is nothing to install or build.

- **Move:** mouse, finger, arrow keys or WASD
- **Pause:** P or Esc; it also pauses when the window loses focus

The dive speeds up and jellyfish come more often the deeper you go. Your deepest dive is saved in the browser.

## How it is made

One HTML file: plain JavaScript drawing on a 2D canvas, with no libraries or image assets.
The fonts come from Google Fonts, with system fonts as the fallback when offline.
