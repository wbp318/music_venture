# Cover Art Prompts

Designed for Midjourney v7 / Ideogram / DALL-E. Square 1:1 (3000x3000 final for Spotify). No text in image — Spotify overlays artist name. Painterly, NOT photographic. Generate 4 candidates per prompt, pick best, run a slight color/composition variant for each new release so the catalog feels cohesive but not duplicated (which can flag spam filters).

---

## Persona A — Misterios del Alba

**Visual system:** Deep midnight blue + warm gold + cream-white. Rosary motif. Dawn light. Single rose. Painterly watercolor + gold leaf. Sacred, ethereal, contemplative.

### V1 — Rosary arc + dawn rays (lead cover for Track 1)
```
Album cover artwork. A flowing arc of rosary beads suspended across a deep midnight blue background, beads catching warm dawn light. Single stylized white rose at lower edge with gold leaf accents on petals. Soft dawn rays emerging from upper-left corner. Painterly watercolor and gold leaf style, oil-paint texture. Sacred, contemplative, ethereal. No text, no human figures, no religious symbolism beyond the rosary itself. Square format. --ar 1:1 --style raw --v 7
```

### V2 — Single rose with rosary halo
```
Album cover artwork. Deep navy and midnight blue gradient background. A single stylized white rose centered, softly glowing as if in dawn light, with rosary beads encircling it like a halo. Warm gold leaf accents on petal edges. Painterly watercolor texture, oil-paint feel. Devotional, sacred, ethereal, contemplative. No text, no human figures. Square format. --ar 1:1 --style raw --v 7
```

### V3 — Wooden rosary on velvet
```
Album cover artwork. Wooden rosary beads with simple cross laid on midnight-blue velvet, soft dawn light from upper corner casting gold tones across the beads. Subtle gold leaf detailing. Painterly oil-paint aesthetic, devotional, quiet, sacred. No text, no human figures. Square format. --ar 1:1 --style raw --v 7
```

### V4 — Abstract stained glass dawn
```
Album cover artwork. Abstract stained glass design in deep midnight blue and warm gold. Geometric patterns suggesting dawn light through cathedral windows. Single stylized rose motif at center. Painterly, sacred, contemplative. No text, no human figures. Square format. --ar 1:1 --style raw --v 7
```

---

## Persona B — Terço da Aurora

**Visual system:** Deep maroon + cream + gold + Marian blue accent. Brazilian basilica silhouette (Aparecida twin-tower style). Candle. Marian ribbon. Painterly. Distinct enough from Persona A that they read as separate artists.

### V1 — Basilica silhouette + candle (lead cover for Track 1)
```
Album cover artwork. Distant silhouette of a Brazilian Marian basilica with twin towers, in the style of Aparecida, against a deep maroon-and-cream dawn sky. Single lit candle in lower-right foreground with golden flame. Blue Marian ribbon detail at lower-left edge. Painterly watercolor and oil-paint style. Sacred, devotional, peaceful. No text, no human figures. Square format. --ar 1:1 --style raw --v 7
```

### V2 — Candle alone with rosary
```
Album cover artwork. Single tall church candle with warm golden flame at center, deep maroon and cream painterly background suggesting dawn light. Faint rosary beads draped over base of candle. Subtle blue Marian ribbon detail. Painterly oil-paint aesthetic, devotional, contemplative. No text, no human figures. Square format. --ar 1:1 --style raw --v 7
```

### V3 — Abstract Marian veil
```
Album cover artwork. Abstract stylized Marian silhouette (suggested only, no facial features, no detailed body), shrouded in deep blue Marian veil, against maroon and cream painterly dawn sky. Soft gold halo glow. Painterly watercolor with gold leaf accents. Brazilian Catholic devotional aesthetic. Sacred, peaceful, contemplative. No text, no detailed human features. Square format. --ar 1:1 --style raw --v 7
```

### V4 — Basilica + rosary in foreground
```
Album cover artwork. Brazilian basilica twin-tower silhouette against painterly maroon dawn sky, cream and gold light tones. Faint wooden rosary beads laid in lower foreground catching warm light. Blue Marian ribbon detail at edge. Painterly oil-paint style, sacred, devotional. No text, no human figures. Square format. --ar 1:1 --style raw --v 7
```

---

## Per-track variation strategy

For each new release, take the lead cover (V1) and run a small variation:
- Swap which mystery's color tone dominates (gozosos = warmer gold, dolorosos = darker blue, gloriosos = brighter cream-gold, luminosos = pale blue-white)
- Rotate the rosary arc angle slightly
- Move the rose / candle to a different position

This keeps catalog visually cohesive (algorithm + human pattern recognition) without producing identical art (spam filter risk).

## Negative prompts — append to every generation

`no text, no letters, no logos, no watermarks, no human faces, no realistic human figures, not photographic, no AI-image-generator artifacts, no extra fingers or limbs`
