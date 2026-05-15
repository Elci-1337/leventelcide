# /assets — Portrait files

Drop your five black-and-white portrait JPGs here under the following exact
filenames. The HTML references them and they are mapped to specific slots in
the Über-Section (`#ueber`).

| File                 | Slot in `#ueber`                              | Suggested shot     |
|----------------------|------------------------------------------------|--------------------|
| `portrait-01.jpg`    | Hero — neben dem Operator-Text, Spalte 5/12   | Frontal, Hand am Kinn, intensiver Blick (das "Statement"-Bild) |
| `portrait-02.jpg`    | Strip, Position 1/4                            | Über-die-Schulter / Halbprofil im weißen Sweatshirt           |
| `portrait-03.jpg`    | Strip, Position 2/4                            | Profil, dunkles Shirt, Blick nach unten                       |
| `portrait-04.jpg`    | Strip, Position 3/4                            | Sitzend, nachdenklich, grauer Sweater                         |
| `portrait-05.jpg`    | Strip, Position 4/4                            | Profil leicht abgesenkt, dunkles Shirt                        |

## Specs
- Format: JPG (or WebP if you swap the `src` accordingly)
- Aspect ratio: `4:5` (the layout crops anything else)
- Min size: 1200px on the long edge (renders sharp on Retina @ ~600px display)
- Color: black-and-white (CSS adds `grayscale` as a safety net regardless)

## Caption
The hero portrait carries a caption ("Levent Elci · Operator") below it.
The four-photo strip is uncaptioned by design — it reads as an editorial
composition.
