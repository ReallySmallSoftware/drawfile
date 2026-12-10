# DrawFile format

A Draw file is a header followed by zero or more objects. Words are little-endian. Coordinates are signed Draw units, 1/46080 inch (256 per OS unit), with y increasing upwards. A colour is `&BBGGRR00`. `&FFFFFFFF` is transparent.

An object's bounding box should enclose the largest area it can paint. This DrawFile uses it to skip objects that miss the area being redrawn. Its overlap test treats both low and high edges as inclusive. A box that is too small can therefore cause an object to be skipped; XDRW layers are also limited to their computed box. An object this DrawFile does not recognise is skipped by its size word. A type whose value, after the DrawPlus and Vector bytes described below, is `&100` or greater is first offered to `Service_DrawObjectRender`, and is left undrawn if that service is not claimed.

## Rendering model

Draw coordinates are signed integers in Draw units, 1/46080 inch (1/640 point), with y increasing upwards. `DrawFile_Render` applies its supplied affine transformation to those coordinates; if none is supplied, it uses the identity transformation. The matrix coefficients are 16.16 and its translations are in Draw units. The resulting coordinates are mapped to the current screen, sprite or printer output.

Objects are rendered in file order. Later objects are painted over earlier objects. Groups render their children in order; a replicate or radiate renders each generated copy in the order produced by its container.

The stored bounding box is used for redraw culling. A renderer can skip an object whose box does not overlap the requested redraw area. XDRW off-screen layers are also allocated from the tagged object's box, joined with CONTENT object boxes. Painting outside an object's box can therefore be skipped or clipped. Boxes should include all fills, strokes, images and transformed content.

The format specifies geometry, colour, transparency and compositing. It does not specify the renderer's anti-aliasing or coverage method, palette dithering, caches, the size of a gradient lookup table, coarse radial-gradient evaluation, or how non-path objects are made translucent in layers. Those are implementation details. This implementation's coverage and quality choices are described in XDraw.

## Header

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 4 | `"Draw"` |
| 4 | 4 | Major version, 201 |
| 8 | 4 | Minor version, 0 |
| 12 | 12 | Name of the program that wrote the file, padded with spaces |
| 24 | 4 | x low of the bounding box |
| 28 | 4 | y low |
| 32 | 4 | x high |
| 36 | 4 | y high |

A file with a header and no objects is legal. Its bounding box is then undefined. A header whose first word is not `"Draw"` is rejected. A major version above 201 is rejected.

## Object header

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 4 | Type word |
| 4 | 4 | Size of the object in bytes, including this header, a multiple of 4 |
| 8 | 16 | Bounding box. The font table has no box, so its data starts at offset 8. The options object has the four words, and they are zero |

Offsets in the sections below are from the start of the object.

### Type word

Bits 0 to 7 are the object type. DrawPlus and Vector store a layer number in bits 8 to 15 and flags in bits 16 to 23. This DrawFile uses that layout when bits 24 to 31 are clear and the low byte is a type it knows (0 to 2, 5 to 7, 9 to 13, 16, 17, and 100 to 109). The layer number is not used for drawing: every layer is drawn. Bit 16 set means the object is never displayed, and it is skipped. Bit 17 is the locked flag, and it is ignored while drawing.

If bits 24 to 31 are set, the word is left as it is. Vantage stores a page, a family and invisibility in those bits. Such an object is not recognised as the type in its low byte, so a path marked that way is skipped rather than drawn. That marking is not implemented here.

| Low byte | Type | What this DrawFile draws |
| --- | --- | --- |
| 0 | Font table | Nothing. The table is kept for the text that follows |
| 1 | Text | The text |
| 2 | Path | The path |
| 3 | Old rectangle | Nothing. The type was never implemented |
| 4 | Old ellipse | Nothing. The type was never implemented |
| 5 | Sprite | The sprite, scaled to the bounding box |
| 6 | Group | The objects inside it |
| 7 | Tagged | The enclosed object, or the extension when the tag is one this DrawFile defines |
| 8 | Unused | Nothing |
| 9 | Text area | The text area |
| 10 | Text column | Nothing on its own. Legal only inside a text area |
| 11 | Options | Nothing. !Draw keeps its view settings here |
| 12 | Transformed text | The text |
| 13 | Transformed sprite | The sprite |
| 14 | Unused | Nothing |
| 15 | Unused | Nothing |
| 16 | JPEG | The JPEG |
| 17 | Grid options | Nothing. !Draw keeps a further set of grid settings here |
| 100 to 109 | DrawPlus and Vector | See below |

## Font table (type 0)

No bounding box. At most one, and it precedes every text object that uses it. Font names are compared without regard to case. Font number 0 is the system font and is not entered in the table.

Each entry is a font number (one byte, non-zero) and a null-terminated font name. The object is padded to a word with zero bytes.

## Text (type 1)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 4 | Text colour |
| 28 | 4 | Background hint, for anti-aliasing |
| 32 | 4 | Text style. Bits 0 to 7 are the font number. Bits 8 to 31 are zero |
| 36 | 4 | x size, in 1/640 of a point |
| 40 | 4 | y size, in 1/640 of a point |
| 44 | 4 | x of the start of the baseline |
| 48 | 4 | y of the start of the baseline |
| 52 | n | Null-terminated text, then 0 to 3 zero bytes to the next word |

For a non-zero font number, the renderer finds the named font and paints
the string with `Font_Paint` at the transformed baseline. The size fields
are in 1/640 of a point; the Font Manager receives them divided by 40,
in 1/16-point units.
The fill word supplies the foreground colour. The background hint supplies
the background used for anti-aliasing. A transparent hint enables font
blending where the renderer supports it. See the [Font Manager
PRM](https://www.riscos.com/support/developers/prm/fontmanager.html).

Font number 0 selects the system font and is not in the font table. The
renderer draws each glyph as a system-font sprite. Its horizontal
transform maps 16 OS units to `xsize` Draw units, and its vertical
transform maps 32 OS units to `ysize` Draw units. Its origin is at
`(base.x, base.y - ysize/8)` before the DrawFile transformation.

Characters are in the ranges 32 to 126 and 128 to 255. If a named font
is unavailable, text and transformed text use Homerton.Medium, or are
omitted if that font is also unavailable. Text areas try
Homerton.Medium, then use the system font. Rendering continues in each
case.

## Path (type 2)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 4 | Fill colour, or `&FFFFFFFF` for no fill |
| 28 | 4 | Outline colour, or `&FFFFFFFF` for no outline |
| 32 | 4 | Outline width, in Draw units. 0 is the thinnest width the device can draw |
| 36 | 4 | Path style |
| 40 | n | Dash pattern, present only when bit 7 of the style is set |
| | n | Path components |

### Path style

| Bits | Meaning |
| --- | --- |
| 0 to 1 | Join: 0 mitred, 1 round, 2 bevelled |
| 2 to 3 | Start cap: 0 butt, 1 round, 2 square, 3 triangle |
| 4 to 5 | End cap, with the same values |
| 6 | Winding rule: 0 non-zero, 1 even-odd |
| 7 | Dash pattern follows the style word |
| 16 to 23 | Triangle cap width, in 1/16 of the line width |
| 24 to 31 | Triangle cap length, in 1/16 of the line width |

The renderer passes triangle cap values multiplied by 16 to `Draw_ProcessPath`, whose cap units are 1/256 of the line width. `Draw_ProcessPath` also applies a mitre limit; the renderer's default is 10.

### Dash pattern

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 4 | Distance into the pattern at which the outline starts |
| 4 | 4 | Number of lengths, n (at most 64 when drawn by the XDRW renderer) |
| 8 | 4n | Lengths, in Draw units, alternating drawn and gap |

### Path components

Each component is a word and then none, one or three coordinate pairs.

| Low byte | Followed by | Meaning |
| --- | --- | --- |
| 0 | nothing | End of the path |
| 2 | one point | Move |
| 5 | nothing | Close the current sub-path |
| 6 | three points | Bezier curve, through the two control points to the third point |
| 8 | one point | Line |

Bits 8 to 31 of the component word are zero.

The renderer sends paths to [Draw_ProcessPath](https://www.riscosopen.org/wiki/documentation/show/Draw_ProcessPath). It flattens a path at the render flatness. For a stroke, it thickens the flattened path and flattens it again. Open sub-paths are closed for filling. A stroke is at least one device pixel wide; width 0 has the same minimum. The XDRW renderer accepts at most 64 dash lengths and uses the fallback when a path's dash pattern exceeds that limit.

## Sprite (type 5)

At offset 24, a sprite in the usual sprite format. It is scaled so that it fills the bounding box.

The sprite header supplies its pixel dimensions, mode, image, optional
mask and palette. The renderer uses the stored palette when present;
otherwise it uses the palette for the sprite's mode. The mask is used
when plotting. The mode's x and y eigen factors are included when the
sprite is scaled to the Draw bounding box.

## Group (type 6)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 12 | Name, padded with spaces |
| 36 | n | Objects, in order. Each lies inside this object's bounding box |

## Tagged object (type 7)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 4 | Tag identifier |
| 28 | n | One complete object, the enclosed object |
| | n | Further word-aligned data, private to the tag |

A tag this DrawFile does not implement is drawn by drawing the enclosed object and ignoring the rest. Poster (`&CC3`) and Impression OLE graphics are handled in that way, as is any other tag. The two tags defined here are `"XDRW"` (`&1600`) and `"XDOC"` (`&1601`).

### Extended object, tag `&1600` (`"XDRW"`)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 4 | `&1600` |
| 28 | n | Fallback: one ordinary Draw object. A group when more than one object is needed |
| 28+n | 4 | Version. 1 is the only version read. Any other version selects the fallback |
| 32+n | 4 | Adler-32 (RFC 1950) of the fallback object's bytes |
| 36+n | 4 | Flags. 0 |
| 40+n | n | Records |

The fallback is what software that does not know the tag draws. If the checksum does not match, this DrawFile does the same: another program has rewritten the fallback and left the records behind. !Draw loads and saves a tagged object unchanged. Its move, rotate and scale have no case for one, so they leave it alone.

A record is a word type, a word size (including those 8 bytes, a multiple of 4) and then the data. An unknown type is skipped. The same type twice uses the last copy. Trailing bytes too short for a record header are ignored. A record with an invalid size or one that runs outside the object selects the fallback. A well-formed record with invalid data follows that record's rule: it may be ignored or may select the fallback when used. A record of types 1 to 8, 10 to 13 or 15 changes the picture. With none of those, the fallback is drawn by the ordinary renderer, so an object that carries only application data looks like its fallback.

The bounding box covers the fallback, the CONTENT objects, the strokes and the images. Enclosing groups cover that box in turn.

#### Processing order

Check USE first. It is honoured only when its data is exactly 32 bytes and the fallback is an empty group of size 36 bytes. Otherwise it is ignored. A USE draws nothing if its opacity is at most zero, its matrix is singular (`a·d = b·c`), its target is missing or circular, or it would be more than four USEs deep.

ID is honoured only when its record data is exactly four bytes. Next apply the Previews and Flat quality checks, then expand MORPH, then render the target and apply the main pipeline. The target is CONTENT when present, otherwise the fallback. IMAGE or IMAGEZ replaces that target.

FILL, STROKE, STROKES and STROKEX affect a single path target only. If CONTENT has more than one object, its paths use their own Draw colours; the XDRW path paints and styles are ignored. This also applies to path objects nested in a CONTENT group.

#### CONTENT (1)

CONTENT is a sequence of complete Draw objects drawn instead of the fallback. Object sizes must fit the record, and nested groups and tagged objects must be well formed. A bad object makes the extension invalid. The fallback remains the picture shown by other software. Without this record the fallback is the object the other records apply to.

#### FILL (2) and STROKE (3)

A paint for the fill or the outline of a single path target. The data is the paint block below. These records do not recolour paths in multi-object CONTENT.

#### STROKEX (4)

One word: the mitre limit, 16.16 fixed point, where 65536 is 1. The default is 10. It applies to the outline and to every STROKES entry. A record shorter than one word is ignored.

#### OPACITY (5)

One word: opacity of the whole target, 16.16, clamped to 0..1. A short record is ignored. The opacity is applied once to the target, so overlapping parts do not become more opaque.

#### CLIP (6)

Path objects. For each pixel, use the maximum fill coverage of the paths, with each path's own winding rule. This coverage clips the target. Path outlines and non-path objects in CLIP are ignored. A malformed path selects the fallback.

#### MASK (7)

One word of mode, then Draw objects drawn into a separate layer to form the mask, with colour mapping disabled. Mode 0 uses luminance: `m = (54R + 183G + 19B)/256` from the premultiplied mask pixel. Mode 1 uses the mask alpha. Other values use luminance. The target's premultiplied RGBA is multiplied by `m`; a transparent mask pixel is black and hides the target. A record shorter than one word is ignored.

#### IMAGE (8)

Replaces the object. The fallback is usually a sprite.

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 4 | Width in pixels, 1 to 16384 |
| 4 | 4 | Height in pixels, 1 to 16384 |
| 8 | 16 | a, b, c, d, 16.16 |
| 24 | 8 | e, f, Draw units |
| 32 | 4wh | Pixels, unpremultiplied R, G, B, A, top row first |

Pixel (u, v), measured from the top left, is placed at `(e, f) + [a c; b d] (256u, 256(height-v))`. With a and d equal to 1, a pixel is one OS unit.

Invalid dimensions or a short pixel array select the fallback. Extra pixel bytes are ignored.

Pixels in the stored image are unpremultiplied. They are premultiplied before filtering. Bilinear filtering samples the four nearest pixel centres, at half-integer image coordinates, and clamps at the image edges. `Nearest` quality selects the nearest pixel. An image covers the parallelogram of its transformed rectangle.

#### APPDATA (9)

Not drawn. Several applications may each store a record. For one application id, the last record is the one that counts.

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 8 | Application id, padded with spaces |
| 8 | 4 | That application's version of its own data |
| 12 | n | Private data |

A program that rewrites the object keeps records whose type it does not know, and may drop them. The checksum tells the application whether the fallback still matches the data it wrote.

#### BLEND (10)

One word: 0 normal, 1 multiply, 2 screen, 3 overlay, 4 darken, 5 lighten, 6 colour dodge, 7 colour burn, 8 hard light, 9 soft light, 10 difference, 11 exclusion, 12 hue, 13 saturation, 14 colour, 15 luminosity. A short record or unknown value is ignored. DrawFile modules that do not know a mode draw it as normal. OPACITY, CLIP and MASK still apply. If there is no backdrop to read, the blend is normal.

Blend modes follow the W3C Compositing and Blending Level 1 specification. The blend function works on unpremultiplied source colour `cs` and backdrop colour `cb`; the premultiplied output is `co = cs(1 − αb) + cb(1 − αs) + αs·αb·B(cb, cs)`, with `αo = αs + αb − αs·αb`. Multiply uses `B(cb,cs) = cb·cs`; screen uses `B(cb,cs) = cb + cs − cb·cs`. Non-separable modes use `Lum = 0.30R + 0.59G + 0.11B` and the specification's `ClipColor`, `SetLum` and `SetSat`. Soft light uses the specification's `D(b)`.

#### IMAGEZ (11)

A compressed IMAGE. An older reader skips the record and, with nothing else to draw, shows the fallback. When both IMAGE and IMAGEZ are present, IMAGE is used.

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 4 | Bits 0 to 23 width. Bits 24 to 31 kind |
| 4 | 4 | Height |
| 8 | 16 | a, b, c, d, as for IMAGE |
| 24 | 8 | e, f, as for IMAGE |
| 32 | 4 | Length n of the stream that follows |
| 36 | n | zlib stream (RFC 1950), deflate, no preset dictionary |

Kind 0 is RGBA: each row is a PNG filter byte (0 none, 1 sub, 2 up, 3 average, 4 Paeth, applied four bytes apart) and then width times 4 bytes of R, G, B, A. Kind 1 is the same with three bytes per pixel and no alpha, drawn opaque. Any other kind selects the fallback. The record is padded to a word. Width and height are 1 to 16384, and the decompressed rows are at most 64 MiB. A bad stream or a bad Adler-32 selects the fallback. IMAGEZ rows are top first, as for IMAGE.

#### MORPH (12)

The keyframes, in order, are CONTENT, or the fallback when there is no CONTENT: 2 to 16 objects, either as one group or as a sequence. Each keyframe is a path, or an XDRW object whose fallback is a path. The record is one word per pair of keyframes, the number of intermediate shapes between them (0 to 256). A missing word repeats the last. At most 15 words are used. A negative word or a count above 256 makes the record invalid, and it is ignored. The renderer draws the first keyframe, then that pair's intermediate shapes, then the next keyframe, each whole shape over the ones before it.

Where two keyframes have the same path elements, each coordinate is interpolated. Elements match only when their low-byte tags and sequence match through the end of the path. Otherwise the first sub-path of each is taken as Bezier curves. A line becomes a curve with control points at one-third and two-thirds of the line. The shorter path has its longest curves split at their midpoint, using de Casteljau's construction, until the segment counts match. Curve length is the sum of the Manhattan lengths of its three control-polygon edges. For closed sub-paths, the second path is cyclically rotated to minimise the sum of squared distances between corresponding segment end points. The path direction is not reversed. If only one sub-path is closed, a straight closing segment is added to the other.

Fill colour, outline colour and width are interpolated, colours in RGB. A colour moving to or from transparent is mixed with white, and the transparent keyframe itself is not painted. The path style comes from the first keyframe while `t < 0.5`, then from the second; its dash bit is cleared. Joins, caps and winding follow that style. Dashes are not drawn.

An XDRW keyframe is drawn as the whole tagged object, keeping its FILL, STROKE and OPACITY. Where both keyframes of a pair have a FILL, or a STROKE, gradient of the same kind with the same number of stops, its points and each stop's offset, colour and opacity are interpolated, and the spread comes from the first keyframe. Where only one has a linear or radial gradient and the other has a solid paint or an ordinary Draw colour, the solid side is treated as the same gradient with every stop in its colour: the paint opacity is the solid paint's, or full for a Draw colour, and each stop is opaque. The spread then comes from the gradient. A missing or transparent paint is not treated this way. Any other pair is interpolated as flat colours.

A keyframe that is an XDRW object has the opacity of its OPACITY record multiplied by the opacity of a solid FILL, or of a solid STROKE when it has no painted FILL. Native keyframes and gradient steps use OPACITY only. If any keyframe is translucent, each shape is drawn at the interpolated opacity. Bit 16 (`&10000`) of any word, with the step count in bits 0 to 15, enables MORPH_FADE: coverage starts at 0 and each shape with opacity `a` uses `a' = a > cover ? 1 − (1 − a)/(1 − cover) : 0`. The rounded `a'` is drawn, then `cover = 1 − (1 − cover)(1 − a')` is updated from that rounded opacity. This makes the combined coverage match the blended opacity. Shapes with zero opacity are skipped. No other bits are defined.

Step `i` between a pair uses `t = round(65536·i/(steps+1))` for `i = 0..steps`. The last pair also draws `i = steps+1`, its end keyframe.

When there are no FILL, STROKE, IMAGE, MASK, CLIP or BLEND records and OPACITY is 1, each shape is drawn directly at its own opacity. Otherwise the expanded shapes become CONTENT, translucent steps are wrapped, and the normal layer pipeline applies to the whole morph.

A step's box is the box of its path coordinates and Bezier control points. If it has an outline of non-zero width, the box is padded by five times the width for mitred joins, or by half the width plus one Draw unit for other joins.

The fallback is normally a group of the keyframes, or of the expanded shapes. If the keyframes are unsuitable, or the shapes cannot be made, the keyframes are drawn without morphing.

#### STROKES (13)

Extra outlines drawn under the path's own outline, the first entry at the bottom. One word n (1 to 16), then n entries.

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 4 | Size of this entry, including these words |
| 4 | 4 | Colour. `&FFFFFFFF` draws nothing |
| 8 | 4 | Opacity, 16.16 |
| 12 | 4 | Width, Draw units |
| 16 | 4 | Path style. Joins, caps and the triangle-cap fields are used. The dash bit is ignored |
| 20 | 4 | Dash offset |
| 24 | 4 | Dash count m. 0 means solid |
| 28 | 4m | Dash lengths, as in a path |

The path is drawn as its fill, then these entries in order, then its own outline. A malformed entry causes the record to be ignored, and the rest of the extension is kept. The XDRW renderer accepts at most 64 dash lengths in an entry; a longer dash pattern uses the fallback. The bounding box covers the widest line. Other software sees only the fallback's own line. A writer can instead put a group of the lines in the fallback and the path in CONTENT.

#### ID (14)

Exactly one non-zero word naming this whole tagged object, extension included, for USE. A record of any other size is ignored. It does not change how the object draws. IDs are local to one file. They should be unique: a duplicated ID is treated as unresolved. An ID may name a USE.

#### USE (15)

A clone. The record data is exactly eight words: the target ID, a, b, c, d (16.16), e, f (Draw units) and opacity (16.16, clamped to 0 to 1). A record of any other size is ignored. The target is drawn at `(x', y') = (e, f) + [a c; b d] (x, y)` with the opacity applied to the whole clone. The target still draws in its own place too. USE replaces everything else in the object: the other drawing records are not used.

The fallback must be an empty group of size 36 bytes. For correct
culling, the tagged object's box must cover the transformed target; give
the empty fallback the same box. The renderer does not check these box
contents when deciding whether USE is valid, but an undersized box can
skip or clip the clone. A USE draws nothing if its opacity is at most
zero, the matrix is singular (`a·d = b·c`), the target is missing or
circular, or the reference chain is more than four USEs deep. With the
required empty fallback, older software draws nothing for the clone. A writer
may instead use a resolved fallback for older readers, but this
renderer then ignores USE and draws that copy, because the fallback is not empty; such a
copy must not contain ID records. A forward reference works. IDs are
found once per render, in groups, fallbacks,
CONTENT, MASK and supported Vector containers, and only in the stored
objects, not in the copies drawn for a USE.

#### Layer composition

When a layer is needed, the target is rendered into a premultiplied RGBA layer. Its device box is the tagged object's box joined with the boxes of all CONTENT objects. A MASK is rendered into a second layer with colour mapping disabled. The target is scaled by the mask alpha, or by `(54R + 183G + 19B)/256` from the premultiplied mask pixel in luminance mode. Transparent mask pixels are black and hide the target. CLIP coverage is then applied, followed by OPACITY and BLEND or premultiplied source-over. Source-over is `dst = src + dst·(1 − αs)`.

A single path target with no MASK or BLEND is drawn directly when opacity is 1 or there is only one paint. The order is fill, STROKES entries from first to last, then the path outline. If opacity is below 1 and at least two paints are present, a layer prevents overlapping paints from being shown twice.

CLIP uses the per-pixel maximum fill coverage of its path objects. Each path uses its own winding rule. Outlines and non-path objects are ignored.

#### Paint

Used by FILL and STROKE.

| Word | Contents |
| --- | --- |
| 0 | Kind: 0 solid, 1 linear, 2 radial, 3 picture |
| 1 | Spread: 0 pad, 1 reflect, 2 repeat |
| 2 | Opacity, 16.16 |
| 3 | The colour, for a solid paint. Zero otherwise |

A linear paint then has x1, y1, x2, y2. t is 0 at the first point and 1 at the second, and a line of equal t is perpendicular to that vector.

A radial paint then has the centre (two words), two radius vectors u and v (the end circle is centre + u cos a + v sin a, so it may be an ellipse), the focal point (two words, not clamped to the end circle), and the focal radius as a fraction of the end radius, 16.16.

Then a stop count n, from 1 to 256, and n stops of offset (16.16, ascending), colour and opacity (16.16).

Stop colours are interpolated linearly in premultiplied RGBA, without gamma correction. A stop's alpha is its opacity multiplied by the paint opacity and, where it is applied per paint, the object opacity. At or before the first stop's offset, use the first stop. Beyond the last offset, use the last stop. Equal offsets make a hard step to the later stop.

Only the low two spread bits are used. Pad (0) clamps t to [0,1]. Repeat (2) uses t modulo 1. Reflect (1) uses t modulo 2 and mirrors values above 1. Value 3 behaves as pad.

For a linear paint, `t = ((P − P1)·(P2 − P1))/|P2 − P1|²` in Draw coordinates.

For a radial paint, transform `P` into the unit frame `P = C + X·u + Y·v`. The end circle is centred at (0,0) with radius 1. Transform focal point `F` into the same frame; the start circle is centred at `F` with radius `fr`, the 16.16 focal radius clamped to [0,1]. At parameter `t`, the circle centre is `F(1 − t)` and its radius is `fr + t(1 − fr)`. Use the largest `t` for which `|X − c(t)| = r(t)` and `r(t) ≥ 0`. The focal point is not clamped. If there is no solution, the pixel is not painted.

A zero-length linear vector, singular radial axes `u` and `v`, or singular device matrix produces a solid paint of the final stop.

A picture paint then has an IMAGEZ body, the data of record 11 without its type and size words: width and kind, height, a, b, c, d, e, f, the stream length and the stream. The transform maps the picture's bottom left to (e, f), with pixels 256 units apart before it is applied. The path clips the picture, in a FILL or a STROKE. Spread 2 (repeat) tiles it along both transformed axes. Any other spread draws one copy, clear outside it. The paint's opacity multiplies each pixel's alpha. The fallback path's own colour should be the picture's average colour, which is all that other software shows.

An unknown kind, or a paint too short for its kind, selects the fallback.

Picture pixels are unpremultiplied and are premultiplied before filtering. Bilinear sampling uses the four nearest pixel centres at half-integer coordinates and clamps at image edges. `Nearest` quality uses the nearest pixel. A non-repeating picture is transparent outside its footprint; a repeating picture wraps in both axes.

#### Limits of the renderer

An off-screen buffer is used for OPACITY, MASK, BLEND, CONTENT that contains more than one path, and a path whose fill and outline are both translucent. A buffer is at most 4 million pixels. Deeper than four nested buffers, the object is drawn as its fallback. If the buffer cannot be claimed, the fallback is drawn.

On the screen, this implementation evaluates a radial paint at the corners of each 4 by 4 pixels and blends in between. Printing evaluates every pixel. `DrawFile$Quality` can force a coarser picture for every XDRW object drawn while it is set. It is ignored while printing. The words are `Nearest`, `Coarse`, `Aliased`, `Previews`, `Flat`, `Full`, `Fast` (Nearest and Coarse) and `Draft` (all of the reductions). `Previews` draws picture fallbacks and does not decompress IMAGEZ. `Flat` draws the fallback of a gradient.

The following are implementation details, not format rules: the exact-area coverage rasteriser uses 1/256-pixel precision, clamps non-zero coverage at 1 and folds even-odd coverage; Aliased quality uses a 50% coverage threshold; this renderer uses a 256-entry gradient table and palette dithering; and its caches do not change the rendered result. For non-path objects in an off-screen layer, it can render once on black and once on white to recover premultiplied colour and alpha. None of these choices is required of another renderer.

Printing draws each XDRW object into a buffer at the printer's resolution, at most 300 dpi and lower when the object would need more than 2 million pixels, and plots it as a 32bpp sprite with a mask. An object that is partly transparent or blended is first drawn over the earlier objects of the diagram on white, so the sprite is opaque.

`DrawFile_DeclareFonts` declares fonts in fallback objects only. Text that exists only in CONTENT or MASK is not declared. The same text belongs in the fallback, or it has to be converted to paths.

With the bounding-box flags of `DrawFile_Render` set, an XDRW object is drawn as its fallback.

### Document settings, tag `&1601` (`"XDOC"`)

The same layout as an XDRW object: fallback, version 1, checksum, flags 0, and then records. The records are APPDATA. This DrawFile does not interpret them. It draws the fallback, which draws nothing: a path with transparent fill and outline, width 0, style 0, and the components move, line, end. Its bounding box is the point (x, y, x, y) inside the drawing's box. A file has at most one, at the top level after the font table. A reader uses the first it finds.

The data is the drawing's own settings: layer names, grid, guides, colour swatches, page setup. It is private to the application named in the APPDATA record.

## Text area (type 9)

The object contains one or more type-10 text columns in order, followed
by a zero word and the area-text header and string. Each column's
bounding box gives its area. The columns are not inferred from an
escape sequence.

| Offset | Length | Contents |
| --- | --- | --- |
| 0 | 4 | Zero, marking the end of the column list |
| 4 | 8 | Reserved |
| 12 | 4 | Initial foreground colour |
| 16 | 4 | Initial background hint |
| 20 | n | Null-terminated text, padded to a word |

These offsets are from the area-text header, after the column list. The
string must contain `\!1` before text is flushed. It is parsed as a
sequence of text and backslash commands. Most commands end with `/`, a
newline, or the end of the string. `\A`, `\V` and `\number` also accept
an omitted terminator. Command letters are case-insensitive. The comment
command requires a newline.

| Sequence | Meaning |
| --- | --- |
| `\!1` | Required format declaration. Other values are an error |
| `\AL`, `\AR`, `\AC`, `\AD` | Left, right, centred or double alignment |
| `\Br g b` | Set the background hint |
| `\Cr g b` | Set the foreground colour |
| `\Dcolumns` | Parsed, but has no effect. It does not create columns |
| `\Fnumber name y-size [x-size]` | Define a font; sizes are in points and x defaults to y |
| `\number` | Select a previously defined font |
| `\Lleading` | Set line spacing, in points |
| `\Mleft right` | Set left and right margins, in points |
| `\Pleading` | Set paragraph spacing, in points |
| `\Uposition thickness` | Set underline position and thickness |
| `\U.` | Turn underlining off |
| `\Vdistance` | Move the text vertically, in signed points |
| `\-` | Soft hyphen |
| Backslash followed by a newline | Force a line break |
| `\\` | A backslash |
| `\;comment` | Ignore through the next newline |

Initial foreground and background hint come from the area header.
Defaults are left alignment, system font, no underline, no vertical
move, 10-point line and paragraph spacing, and 1-point left and right
margins.

Colour commands take three decimal components. If all three are -1,
the colour is transparent; otherwise each component is clamped to
0..255. `\F` font numbers are clamped to 0..99, and sizes to at least
1 point. Font names are limited to 40 characters. `\L` is clamped to
at least 1 point, `\P` to at least 0, and each `\M` margin to at least
1 point. Values too large for the renderer's integer scaling are
rejected. `\D` is clamped to at least 1 but is ignored. `\U` position
is clamped to -128..127 and thickness to 0..255; both use 1/256 of the
current font size. `\V` is clamped to -8388..8388 points. Underline
units follow [Font_Paint Special Characters](https://www.riscosopen.org/wiki/documentation/show/Font_Paint%20Special%20Characters).

The default font is the system font until a font is selected. `\F`
defines a numbered font; `\number` selects one that has already been
defined. If the requested font is unavailable, the renderer tries
Homerton.Medium, then the system font.

Text is wrapped to the available column width, after the margins. The
renderer scans for a fitting line and breaks at a space, hyphen or soft
hyphen when possible. A soft hyphen is painted as a hyphen only when
used as a line break. Left alignment leaves the start unchanged;
centred and right alignment offset the line within the remaining
width. Double alignment distributes the remaining width across spaces,
or between letters when there are no spaces, and is not applied to the
last line. Text is processed in a 255-byte buffer, so a longer line can
be flushed in chunks and may not be justified as one line.

A single unescaped newline between words acts as a space. A run of
blank lines advances by line and paragraph spacing. A backslash
followed by a newline forces a line break. Text starts at the first
column's left margin and one line spacing below its top. Each line
advances down by the line spacing. When it passes a column's bottom,
layout continues at the top of the next column. Text beyond the last
column is not drawn.

Each formatted line is sent to the Font Manager at its computed
position, using the selected font and current colours.

## Text column (type 10)

No data beyond the header. The bounding box is the column. Columns are
laid out in object order and are legal only inside a text area.

## Options (type 11)

!Draw stores the view of the diagram here. This DrawFile does not draw it, and does not read it. The four bounding-box words are zero. !Draw uses the first and discards any further one.

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 4 | Paper size: `&100` A0, then `&100` more for each smaller size, so `&500` is A4, through `&800` for A7 |
| 28 | 4 | Paper limits. Bit 0 show the limits. Bit 4 landscape, otherwise portrait. Bit 8 use the printer's limits |
| 32 | 8 | Grid spacing, floating point |
| 40 | 4 | Grid division |
| 44 | 4 | Grid type. 0 rectangular, otherwise isometric |
| 48 | 4 | Grid auto-adjust. 0 off |
| 52 | 4 | Grid shown. 0 no |
| 56 | 4 | Grid locking. 0 off |
| 60 | 4 | Grid units. 0 inches, otherwise centimetres |
| 64 | 4 | Zoom multiplier, 1 to 8 |
| 68 | 4 | Zoom divider, 1 to 8 |
| 72 | 4 | Zoom locking. 0 none, otherwise powers of two |
| 76 | 4 | Toolbox. 0 absent |
| 80 | 4 | Initial entry mode. Bits 0 to 7: line, closed line, curve, closed curve, rectangle, ellipse, text, select |
| 84 | 4 | Undo buffer size, in bytes |

## Transformed text (type 12)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 24 | Transformation matrix: a, b, c, d are 16.16; e and f are Draw units |
| 48 | 4 | Flags: bit 0 kerning, bit 1 right to left, bit 2 underline; other bits are ignored |
| 52 | 4 | Text colour |
| 56 | 4 | Background hint, for anti-aliasing |
| 60 | 4 | Text style. Bits 0 to 7 are the font number; bits 8 to 31 are zero |
| 64 | 4 | x size, in 1/640 of a point |
| 68 | 4 | y size, in 1/640 of a point |
| 72 | 4 | x of the baseline start |
| 76 | 4 | y of the baseline start |
| 80 | n | Null-terminated text, then padding to a word |

For a named font, the renderer composes this matrix with the DrawFile
transformation and passes it to `Font_Paint`. The baseline is transformed
separately by the DrawFile matrix and is the text origin. The stored
matrix translation is included in the glyph transform. The fill and
background hint work as for type 1. Bit 0 enables kerning and bit 1
enables right-to-left painting. Bit 2 underlines the string, using a
Font Manager underline position of -25 and thickness 15, each in 1/256
of the font size. The units for Font Manager paint commands are
described in [Font_Paint Special Characters](https://www.riscosopen.org/wiki/documentation/show/Font_Paint%20Special%20Characters).

Font number 0 uses the system-font path described for type 1. It uses
the stored matrix, baseline and size fields, but does not use the
background hint or the three flags.

## Transformed sprite (type 13)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 24 | Transformation matrix: a, b, c, d are 16.16; e and f are Draw units |
| 48 | n | A sprite |

The sprite's source origin is its lower-left corner `(0, 0)`. Its
rectangle extends by `width × 2^xeig` and `height × 2^yeig` OS units,
using the mode's x and y eigen factors. The matrix maps that rectangle;
its translation is in Draw units. The renderer composes the matrix with
the DrawFile transformation. The sprite's palette and mask are used as
for type 5.

## JPEG (type 16)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 4 | Width, Draw units |
| 28 | 4 | Height, Draw units |
| 32 | 4 | x resolution, dpi |
| 36 | 4 | y resolution, dpi |
| 40 | 24 | Transformation matrix: a, b, c, d are 16.16; e and f are Draw units |
| 64 | 4 | Length of the JPEG data |
| 68 | n | A JFIF stream, padded with 0 to 3 bytes to the next word |

The width and height are in Draw units; xdpi and ydpi are pixels per
inch. These four words are derived from `JPEG_Info`. The renderer
composes the stored matrix with the DrawFile transformation and passes
it, the JFIF data and its length to `JPEG_PlotTransformed`. This is a
Draw-style transformation matrix, with the same meaning as the matrix
for a transformed sprite. It determines the image placement and scale;
the renderer does not use the four metadata words to construct or alter
it. The JPEG data length must be positive and fit within the object.
See the [Draw file format
PRM](https://www.riscos.com/support/developers/prm/fileformat.html)
and [JPEG PRM](https://www.riscos.com/support/developers/prm/jpeg.html).

## Grid options (type 17)

A further !Draw object for the grid. This DrawFile does not draw it and does not read it.

## DrawPlus and Vector objects

DrawPlus (Jonathan Marten) and Vector use types 100 to 109, in files
whose type is `&AFF` (Draw), `&C56` (VecFile) or `&810` (a DrawLib
library). The file header is an ordinary `"Draw"` header. Layouts below
are the ones this DrawFile reads. A malformed object of one of these
types fails the render with a bad-group error. A simple replicate's
across-by-up grid, a general replicate's instance count and a radiate's
copy count are limited to 4096.

### Library (100)

Drawn as the contained object. The name and the time are not interpreted.

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 21 | Name, null-padded |
| 45 | 3 | Padding, to offset 48 |
| 48 | 4 | Time, seconds since 1970 |
| 52 | n | One object |

### Settings (101)

Editor settings. Recognised so that it is not offered to `Service_DrawObjectRender`, and not drawn.

### Simple replicate (102)

The renderer emits copies row by row, with across index `i` varying
fastest. Copy `(i, j)` is translated by `(i × dx, j × dy)`. Counts
below 1 are treated as 1. Kinds 1, 2 and 4 all use the full
across-by-up grid; kind 3 emits only copies where `i = j`. More than
4096 grid positions (`across × up`) makes the object invalid, including
for kind 3.

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 4 | Kind: 1 horizontal, 2 vertical, 3 diagonal, 4 across and up (a grid) |
| 28 | 4 | Number across |
| 32 | 4 | Spacing across, Draw units |
| 36 | 4 | Number up |
| 40 | 4 | Spacing up, Draw units |
| 44 | n | One object, the master |

### General replicate (103)

Instance objects, then a zero word, then the master object. Each
instance's bounding box receives one copy, in instance-object order.
For master box `B` and instance box `R`, the copy uses separate scales
`sx = (R.x1 - R.x0)/(B.x1 - B.x0)` and
`sy = (R.y1 - R.y0)/(B.y1 - B.y0)`, with offsets
`tx = R.x0 - sx × B.x0` and `ty = R.y0 - sy × B.y0`. Thus
`x' = sx × x + tx` and `y' = sy × y + ty`. A master box with non-positive
width or height draws nothing. More than 4096 instances makes the
object invalid.

### Instance (104)

No data beyond the header. Legal inside a general replicate, where the bounding box is the box of one copy. On its own it is not drawn.

### Mask (105)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | n | One object, the contents |
| | n | One path, the clip |

The contents are clipped to the path. The path's fill is not drawn. Its outline is drawn on top when it has an outline colour. Clipping uses the same off-screen renderer as an XDRW mask, so it runs on the screen and in a sprite at 32, 16 or 8 bits per pixel. When printing, in any other mode, or when the buffer cannot be claimed, the contents are drawn unclipped and the outline is still drawn.

### Radiate (106)

| Offset | Length | Contents |
| --- | --- | --- |
| 24 | 8 | Angle, in radians, as an FPA double: the sign and exponent word first, then the low word |
| 32 | 4 | Number of copies, including the original |
| 36 | 4 | Centre. 0 centre, 1 top left, 2 top centre, 3 top right, 4 centre right, 5 bottom right, 6 bottom centre, 7 bottom left, 8 centre left, of the master's bounding box |
| 40 | n | One object, the master |

The angle is in radians. Copy count values below 1 are treated as 1;
more than 4096 copies makes the object invalid. Copy `i`, in increasing
order from 0, is transformed as `P' = C + R(i × angle)(P - C)`, where
`C` is the selected point on the master's bounding box and `R` is the
anticlockwise rotation matrix. Copy 0 is the untransformed master.

### Skeletons (107 and 108)

Editing aids for the two replicate types. Recognised and not drawn.

### Pattern (109)

GridPro pattern data. Recognised and not drawn.

## Known, and not implemented

Compressed Draw files start with `"DrwC"` rather than `"Draw"`. Chameleon, Poster and Vector use filetype `&C4B` (CmprDraw), and a compressed VecFile keeps type `&C56`. The compression is LZW. This DrawFile rejects the file, as it does any file that is not a Draw file.

!Draw has transformed variants of the text area and the text column. !Draw never writes them, and this DrawFile has no implementation of them.

Vantage object types, and Vantage tags other than an ordinary type 7, are not special-cased. A Vantage tag is drawn as its enclosed object. A Vantage object type is skipped, after `Service_DrawObjectRender` when the type is `&100` or above. Objects whose top byte is non-zero, which is how Vantage records a page and a family, are not reduced to the type in the low byte.
