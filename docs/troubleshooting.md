# Troubleshooting AI Dance Video Output

Ordered by how often each problem appears. Change one input per attempt.

## Feet clipped or the lower legs cut off

1. Check the source: the whole body must be inside the frame with margin.
2. Widen the frame shape — 16:9 keeps more horizontal travel than 9:16.
3. Choose a routine that travels less (a stationary two-step rather than a routine
   with steps across the floor).
4. Only then change the model.

## Hands unclear or merged into the torso

- Use a photo where arms are separated from the body.
- Visible fingers matter when the gesture is central — Babydoll's side-to-side
  shift and Glow Stick's prop handling both depend on readable hands.
- Avoid strong colour filters; they flatten the outline between hand and clothing.

## Outfit drifts between frames

- Pick an evenly lit photo with an unambiguous garment shape.
- Keep the crop tight enough that the clothing fills a useful part of the frame.
- A busy mural or several people in the background make the outfit harder to
  isolate.

## The background differs from the reference

The reference transfers motion, not scenery. Decide which matters for the shot:

- If the routine is recognisable on its own, a different setting is fine.
- If a prop drives the move, check that the hand which should hold it is visible at
  the start and at the moment the prop reaches its highest point.

## The lead looks too small in a group routine

9:16 emphasises the lead; 16:9 preserves the spacing between three performers.
For a trio routine, pick the frame based on whether the spacing is part of the
joke.

## The render is unavailable for the chosen model

Fast and Pro top out at 15 seconds. References longer than that require Ultra:
switch the model, shorten to a 15-second subset, or accept the higher credit cost.

## Nothing improved after several attempts

Keep a baseline export. Replace the photo, change the model, and change the frame
shape one at a time, naming each file after the input it used — otherwise the
results cannot be compared.
