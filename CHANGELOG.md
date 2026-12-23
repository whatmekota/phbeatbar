# Changelog

## 0.3.2

- **The bar rests when it has nothing to show.** Switched off, it does no work at all; switched on with no script and no generated motion, it looks four times a second instead of on every frame. It is back on the next frame when you switch it on, a script loads, the video changes or the stroke starts moving, so the first beat is where it was.

## 0.3.1

- **A button on the player**: with playhound 2.3.4 you can put **Show or hide the beat bar** on the bottom bar or the phone's strip over the video (Settings → Player controls), and it lights up while the bar shows.

## 0.3.0

Needs playhound 2.2.8 or newer (plugin API 7).

- **Generated motion in its own shape**: each stroke's top is where playhound's generator has it (late for a saw, early for a pulse, halfway for the rest), a beat's colour is the speed of the half stroke into it, and the stroke guide draws the path in the stroke's shape instead of always a sine.
- The stroke guide's marker for generated motion follows the stroke as the generator makes it: an inverted device no longer turns it upside down, and your range no longer squeezes it.
- **Achievements**, in Stats → Achievements: 100, 1,000 and 10,000 beats on the bar, and a minute of beats at 180 a minute or faster.
- What kept it running on playhound 2.0 and 2.1 is gone.

## 0.2.2

- **Skip strokes shorter than**: a new setting under Beats. A stroke that travels less than this much of the range gets no beat; a small flick or bounce becomes part of the stroke around it. 0% (the default) marks every stroke, as before.

## 0.2.1

- The **hit marker takes the markers' shape**: a ring for circles, a hollow heart for hearts, a star, paw or diamond outline for the others, with the pointer under it if picked. The beat lands in it and pops, in its own colour.
- The **Hearts** look has its big hollow heart at the left end, for the beat to land in.
- **Tall videos keep your settings** instead of switching to a Portrait look: the bar sits over the picture and its length is measured on it, and a shorter bar looks less far ahead (at least 1.5 s) so the beats keep their spacing. On a very short bar fast beats are spread out, never piled up.
- The **Portrait** look and the **Video shape** setting are gone. A saved Portrait look, or "always the Portrait look", becomes Custom with the values it set.
- Picking a look keeps it picked (a test makes sure of it).

## 0.2.0

- **Looks** in one click: **Classic centre**, **Hearts** and **Portrait**. Changing anything they set makes the look Custom.
- **Video shape: Auto** (the default): a tall video gets the Portrait look, over the picture itself rather than the black bars (playhound 2.2+).
- Where the beat lands: **at the start** or **in the middle**, with past beats carrying on, greyed.
- **Markers**: circles, hearts, stars, paws or diamonds, drawn as vector shapes; one colour (pink, white, the theme's accent) or by speed; sized by stroke length or all the same.
- **Hit marker**: a ring, a ring with a pointer, or none.
- The bar's place: any edge, left, centre or right along it, and its **length** up to the whole width of the picture; the dark strip can be turned off.
- When the strokes stop inside the lookahead, the last ones fade out; generated motion's further beats fade, its future being a guess.
- **Metronome sounds**: soft click, wood block, tick and pop, made with Web Audio. Picking one plays it; a palette command plays it again.
- Stroke tops are off by default. The strokes-a-minute label can be turned off.
- With playhound 2.2: dims and counts down during an edge (or hides, a setting), keeps clear of the player's bars as they show and hide, follows generated motion from its first beat, and repaints on a theme change. Still runs on 2.0.

## 0.1.0

First version, for playhound 2.0 and newer.

- A **beat meter** over the video: the stroke script's beats scroll to a hit zone that flashes as they land. Spacing is tempo, size is stroke length, colour is speed on the heatmap scale; thin lines mark the tops.
- A **stroke guide**: where the stroke is now, and its path over the next seconds.
- Follows pause, seeking, playback speed and the script offset. Without a script, follows generated motion (music sync, tap tempo, Manual).
- Settings: style, position, size, opacity, lookahead, stroke tops, generated motion, and a metronome tick (off by default).
- **Shift+B** (or the command palette) shows and hides it; panic hides it.
