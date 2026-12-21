# Contributing to darkmini

Thank you for your interest in contributing to darkmini! The aim is to keep the rEFInd theme clean, dark and minimal, with consistent visuals and editable source files.

## Adding or updating icons

Every new or modified icon must include both its editable SVG source in `source/` and the corresponding exported PNG in `icons/`. Both files must have the same base name, for example:

- `source/os_example.svg`
- `icons/os_example.png`

Use lower-case file names and follow the existing rEFInd naming conventions (`os_*`, `func_*`, `vol_*`). For operating system icons, use the identifier recognised by rEFInd; if it is not obvious, explain how the icon will be selected.

### Templates and export sizes

Start with the appropriate Inkscape template rather than creating a new document from scratch.

| Icon type | SVG template | PNG size | Export DPI |
| --- | --- | --- | --- |
| Operating system (`os_*`) | [os_template.svg](source/os_template.svg) | 128 × 128 px | 30.72 |
| Function (`func_*`) | [func_template.svg](source/func_template.svg) | 48 × 48 px | 11.52 |
| Volume badge (`vol_*`) | [vol_template.svg](source/vol_template.svg) | 32 × 32 px | 7.68 |

The templates use a 400 × 400 px SVG page. Preserve the page size, viewBox and guides. The placeholder shape shows the intended position and scale; replace it with your artwork rather than exporting it.

For other assets, follow the dimensions and layout of the corresponding existing files.

### Visual style

Use the palette defined in [`source/colors.txt`](source/colors.txt):

| Colour | RGBA hex |
| --- | --- |
| Base | `#ECF0F1FF` |
| Secondary | `#C2C2C2FF` |
| White | `#FFFFFFFF` |

- Use the base colour for the main artwork; use the secondary colour or white where needed.
- Keep the design simple and legible at its final display size. Avoid unnecessary detail, gradients and effects that do not fit the existing theme.
- Position and scale the artwork using the template guides. Preserve the logo's proportions and use optical judgement for unusually wide or tall shapes.
- For operating system icons, the guides correspond to a nominal 64 × 64 px artwork area within the 128 × 128 px export. Wider or taller artwork may extend beyond this area when necessary to match the visual balance of the existing icons.
- Follow the positioning in the relevant template; volume badges are intentionally positioned differently from operating system icons.
- Keep the background transparent. Use actual transparency for cut-outs rather than filling them with the theme's background colour.

### SVG sources

- Keep the SVG artwork editable as vectors, not embedded raster images or externally linked resources.
- Prefer paths and shapes so that the artwork can be rendered without installing additional fonts.
- If the SVG is based on third-party artwork or a logo, include a link to its original source and identify any applicable licence or usage terms in the pull request. Ensure you have permission to redistribute and modify the artwork, and retain any required notices.

### PNG export

Export the **entire page**, not the drawing or selection, as a transparent 8-bit RGBA PNG at the size listed above. Export it from the corresponding SVG after making all changes, and do not edit the PNG independently.

For example, from the repository root, using Inkscape:

```sh
inkscape source/os_example.svg --export-area-page --export-width=128 --export-height=128 --export-filename=icons/os_example.png
```

Compare the resulting PNG with neighbouring icons on a dark background and check the transparency, positioning and legibility.

## Theme configuration

Keep the default configuration minimal and suitable for general use. Features or settings intended for specific setups should remain optional and should not be enabled by default without prior discussion.

If a change affects `theme.conf` or `theme-mini.conf`, explain why it is needed and how it affects users of the existing configuration.

## Submitting a pull request

- Target the `master` branch and give the pull request a clear title and description.
- Multiple icons may be included in one pull request. Keep unrelated changes to a minimum.
- For new icons, attach a preview at the intended display size and identify the operating system or other intended use.
- Explain the reason for any changes to existing assets or configuration.
- Before submitting, check that each changed icon has both its SVG source and matching PNG export, uses the appropriate template and palette, and matches the existing theme.

If you would like to request an icon rather than create one yourself, please use the [icon request issue template](.github/ISSUE_TEMPLATE/request-to-add-icons.md).
