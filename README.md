# Photo to Dance Video: A Parameter Guide

A reference for turning one still photo into an AI dance video — which shot to use,
which frame shape to pick, what each model actually supports, and how the credit
cost is calculated.

Parameters are taken from the live templates on [TrendRemaker](https://trendremaker.com/trends/),
where every row below can be verified on its own template page.

## Contents

- [How it works](#how-it-works)
- [Template parameters](#template-parameters)
- [What the photo needs to show](#what-the-photo-needs-to-show)
- [Model, duration and resolution](#model-duration-and-resolution)
- [Credit costs](#credit-costs)
- [Common failures and fixes](#common-failures-and-fixes)
- [FAQ](#faq)

## How it works

A photo to dance video tool uses your picture for the performer's appearance and a
reference clip for the steps, gestures and timing. Only motion is carried over from
the reference: the face, clothing and visible accessories come from the photo.

The reference also sets the clip length. That matters more than most settings,
because model availability and the credit cost both follow the duration — a
30-second reference cannot be rendered on the models limited to 15 seconds.

## Template parameters

Four representative templates. The full list is on the
[trends index](https://trendremaker.com/trends/).

| Template | People or pets | Length | Frame | Credits (720p) | Est. price |
|---|---|---|---|---|---|
| Babydoll Dance AI | 1–3 (lead required) | 14s | 9:16 | 23 (Fast) | ≈ $6.51 |
| Glow Stick Dance AI | 1–3 (lead required) | 10s | 16:9 or 9:16 | 16 (Fast) | ≈ $4.53 |
| Fish Cutting AI | 1 | 10s | 16:9 | 16 (Fast) | ≈ $4.53 |
| Bad Times AI | 1 | 30s | 9:16 | 96 (Ultra) | ≈ $27.15 |

Notes on the rows above:

- **Babydoll Dance AI** — a centre dancer between two side performers. The photo
  needs to show stance, clothing and shoes; the routine is built on repeated
  weight shifts.
- **Glow Stick Dance AI** — three dancers in low light with glowing props. Use a
  well-lit photo even though the scene is dark: the model reads the face and outfit
  from the source, not from the reference lighting.
- **Fish Cutting AI** — a wide frame keeps the cook and the length of the fish in
  the same shot, which is what makes the scale read.
- **Bad Times AI** — a 30-second reference, so Fast and Pro are unavailable; it
  requires Ultra. Halve the cost by choosing 480p instead of 720p.

A fifth common template, [Sheru Bhai AI](https://trendremaker.com/trends/sheru-bhai-ai/),
is a 9-second, one-or-two-person routine at 15 credits on Fast 720p.

## What the photo needs to show

### Solo routines with footwork

Use a full-body photo with the feet inside the frame and a small margin of space
around the body. If a shoe is already cut off by the image boundary, the model has
less information about the outfit when the reference calls for a step.

Look at the file at normal size rather than as a thumbnail. You should be able to
tell where one arm ends and the other begins, and separate the face from the
background.

### Group routines

One photo drives the lead. Supporting slots accept optional photos for the other
performers, and roles left empty are filled by the model. Load the lead first and
add the others separately.

### Reaction and skit templates

These need the face and upper body, not the feet. A closer source often works
better here than a full-body shot, because the gestures in the reference are the
part that has to stay readable.

### Pets

A single photo of the animal, whole body in frame where possible. Fill the frame
with the subject rather than leaving it small in a wide scene.

### Accepted files

JPG, PNG or WebP, up to 8 MiB per photo and 10 MiB in total per generation.

## Model, duration and resolution

- **Fast, Pro** — clips up to 15 seconds.
- **Ultra** — up to 30 seconds, and required when the reference is longer than 15
  seconds regardless of quality.
- **Resolution** — 480p, 720p or 1080p. Available options differ by model and
  template, so check the enabled choices in the studio rather than assuming all
  three are offered.
- **Frame shape** — 9:16, 1:1 or 16:9. Changing the frame does not change the
  credit cost.

Credits scale with the reference length and round up. Reference values: 5 seconds
on Fast at 720p = 8 credits, 10 seconds on Fast at 720p = 16 credits.

## Credit costs

Pricing below uses the largest one-time pack, $99 for 350 credits, so the rate is
about $0.283 per credit. Subscriptions lower the per-credit rate; 480p roughly
halves the credit count for the same clip.

| Duration | 720p credits (Fast) | Est. price | 480p credits | Est. price |
|---|---|---|---|---|
| 10s | 16 | ≈ $4.53 | 8 | ≈ $2.26 |
| 14s | 23 | ≈ $6.51 | 12 | ≈ $3.39 |
| 15s | 24 | ≈ $6.79 | 12 | ≈ $3.39 |

A confirmed failed render releases the reserved credits. Finished MP4s are
available in the account's video list for seven days — download a copy before
starting another version.

## Common failures and fixes

**Feet cropped out of the frame.** Check the source photo first. A full-body image
with extra floor space gives the model more to work with. If the source already
shows the whole body, try a wider aspect ratio or a routine that travels less.

**Hands merging into the torso.** Pick a photo where the arms are separated from
the body and the fingers are visible. Gestures are the first thing to break when
the hands are unclear.

**The outfit changes between frames.** Use a more evenly lit source in which the
colour and shape of the clothing are unambiguous. Strong filters and busy
backgrounds are common causes.

**The stage looks different from the reference.** The reference supplies motion,
not scenery. Check whether the main move still reads; a different background is
acceptable when the goal is the same routine, but a missing prop matters if the
move depends on holding it.

**Change one input at a time.** Replacing the photo, switching the model and
changing the frame shape in the same attempt tells you nothing about which change
helped. Export the first result as a baseline, then vary one setting.

**The output has no audio.** The reference guides movement; the model generates a
new clip without the reference soundtrack. Music or captions are added afterwards
in an editor, with whatever rights apply.

## FAQ

**Do I need a full-body photo?**
Only for routines built on footwork. For gestures near the face, a portrait can be
the better source.

**How many photos do I need?**
One lead photo per generation. Group templates accept optional extra photos for
supporting performers; empty roles are filled by the model.

**Why is the 30-second template more expensive?**
Credits follow duration. A 30-second reference also rules out the models limited to
15 seconds, so the cheapest per-second option is unavailable.

**What happens if the render fails?**
A confirmed failure releases the reserved credits. No subscription is required to
buy credits.

**How long is the finished video available?**
Seven days in the account's video list, from the same place you download the MP4.

## Contributing

Corrections and missing parameter sets are welcome — open an issue with the
template name and the number you measured in the studio.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
