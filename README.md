# ChipSet Mixer

An interactive CMF (colour, material, finish) chip visualizer. Pick a Pantone colour, set the finish and texture, and see it on a rendered injection-moulded colour chip. Save the chips you like to an inspiration board.

**Use it online:** https://blastpheem.github.io/chipset-mixer/

## What it does

- **Pantone match:** search a Pantone Solid Coated colour by number or name, or type a hex value, and the chip recolours.
- **Spectrum search:** type a colour word (teal, dusty pink, warm grey), a hex value or a Pantone code, or click the hue map, and get a grid of up to 160 nearby Pantone colours. Set the search range in ΔE 2000, filter solid or metallic, and sort by closeness or by hue. The nearest five matches stay listed below.
- **Finish:** gloss level, solid, metallic (flake or painted metallic), pearl, or translucent. Translucent chips are modelled as a moulded part with real wall thickness, so you can see refraction and the stepped thickness bands.
- **Texturizer:** mould-texture families modelled on Yick Sang texture plates (sand, pebble, leather, hairline, weave, wood grain, geometric), with depth and scale controls.
- **Viewing:** zoom on the chip, tilt and light height, white or black backdrop, and a **light sweep** that orbits the light around the still chip so you can judge highlights and texture.
- **Inspiration board:** "Choose" adds the current chip to a board (white or black background). Boards are kept in your browser.
- **Colour family gallery:** browse neighbouring Pantone colours.
- **Photo palette:** drop, choose or paste a photo and click up to five spots. Each spot is averaged over a small patch and becomes a chip on the nearest solid Pantone. The chips sit side by side on a palette board, and each has its own edit panel (Pantone, finish, gloss, metallic, texture, zone). Drag a marker to resample, then add the chips to the inspiration board or export them for KeyShot.
- **KeyShot export:** "KeyShot .csv" saves the current chip, or the whole board, as a colour file for the KeyShot Color Library (one `Name;#RRGGBB` line per colour). In KeyShot, select a colour group in the Color Library and import the file. Only the colour carries over; set gloss, texture and flake on the KeyShot material.
- **Display calibration:** an optional per-screen adjustment. It changes only what this page shows, never the stored values.

## Important: values are approximate

- **Pantone** colours are shown as approximate sRGB values. They are not official Pantone data and a screen cannot show them exactly. For approvals, use a physical Pantone guide and a calibrated viewing booth. PANTONE® is a trademark of Pantone LLC. This project is not affiliated with or endorsed by Pantone.
- **Texture** families are procedural approximations drawn from photos of Yick Sang plates. They are not official Yick Sang specifications or codes. Confirm the real texture against the physical plate with your mould maker.
- Rendering is an artistic approximation of the real part, meant for early design exploration.

## Run it yourself

It is one static HTML file with no build step and no server code.

- Open `index.html` in a browser, or
- Fork this repo and turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).

Your chips, board and settings are saved in your own browser's local storage only. Nothing is uploaded.
