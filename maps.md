# SeasonLink texture maps

Two small grayscale and color maps beside a leaf texture tell SeasonLink how it turns and falls.
No code.

![Vanilla leaves: texture, season map, cut map](https://plunderengine.com/uploads/seasonlink-leaf-maps-1.png)
![Vanilla leaves: texture, season map, cut map](https://plunderengine.com/uploads/seasonlink-leaf-maps-2.png)

*Top: the leaf texture. Middle: its season map. Bottom: its cut map.*

## Example

![Autumn in game: leaves turning and falling](https://plunderengine.com/uploads/example.png)

*No shaders. Each tree turns on its own time as the season map runs through it, and the leaves
falling are the pieces the cut map drew.*

## Naming

Same folder as the texture, the texture's name plus a suffix.

| File | Map |
| --- | --- |
| `oak_leaves.png` | your texture |
| `oak_leaves_sm.png` | season map |
| `oak_leaves_fm.png` | cut map |

Same size as the texture, or that divided by a whole number. Draw the cut map at full size.

## Season map `_sm`

Grayscale, read per pixel. It sets **when** each pixel changes colour.

- **White** turns first
- **Gray 128** turns on schedule
- **Darker** turns later
- **Black** never changes: wood, bark, twigs

Paint soft gradients: tips and edges early, veins late.

## Cut map `_fm`

Flat colour per leaf. It sets **which pixels fall together** as one leaf.

- One flat colour per leaf, pencil, no anti-aliasing
- Touching leaves need different colours; 4 to 6 colours is plenty
- The texture tiles, so a leaf can wrap across the edge
- **White `FFFFFF`, black `000000` and transparent pixels never fall**

No cut map: the texture still changes colour but nothing falls.

Load your pack and run `/seasonlink cycle` to watch a year go by.
