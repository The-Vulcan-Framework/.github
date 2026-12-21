# Vulcan Brand Guidelines

## Overview

This document defines the visual identity and brand standards of
**The Vulcan Framework**, including logos, icons, colors, typography,
and other visual assets.

These guidelines ensure a consistent and recognizable visual identity
across all official repositories, documentation, websites, applications,
presentations, and software integrations.

## Brand Identity

The official name of the project is **The Vulcan Framework**.

The following naming conventions apply:

- **The Vulcan Framework** – Full official project name.
- **Vulcan** – Short project name.
- **Vulcan Core** – Example of an official framework component name.
- **vulcan-** – Official Rust crate name prefix.

Always preserve the capitalization and spelling of official brand
and component names.

## Logo Usage

Always use official Vulcan logos and visual assets provided through
the [official graphics repository](https://github.com/The-Vulcan-Framework/the-vulcan-framework.github.io/tree/master/resources/graphics).

When using Vulcan logos:

- Preserve the original proportions and aspect ratio.
- Maintain the original geometry and composition.
- Use only approved colors and official variants.
- Maintain adequate clear space around the logo.
- Ensure sufficient contrast against the background.
- Use transparent backgrounds whenever appropriate.

Do not:

- Stretch, rotate, distort, or crop the logo.
- Modify individual logo elements.
- Apply unauthorized colors, gradients, shadows, or visual effects.
- Recreate the logo using alternative typography.
- Combine the logo with unrelated symbols or branding.
- Use the logo in a way that implies unauthorized endorsement.

## Color Palette

The Vulcan visual identity uses a minimal color palette designed
to support both light and dark environments.

| Color | HEX | RGB | Purpose |
| --- | --- | --- | --- |
| Primary Black | `#000000` | `0, 0, 0` | Primary elements in light mode |
| Primary White | `#FFFFFF` | `255, 255, 255` | Primary elements in dark mode |
| Vulcan Orange | `#FF5722` | `255, 87, 34` | Accent and signature elements |

**Vulcan Orange** is the signature color of The Vulcan Framework
and remains consistent across all supported color schemes.

## Light and Dark Mode

Official Vulcan visual assets support both light and dark color schemes.

| Element | Light Mode | Dark Mode |
| --- | --- | --- |
| Primary | `#000000` | `#FFFFFF` |
| Accent | `#FF5722` | `#FF5722` |
| Background | Transparent | Transparent |

Adaptive SVG assets are preferred for websites, documentation,
GitHub repositories, and other compatible digital environments.

Static variants may be used in environments that do not support
adaptive color schemes.

## Icons

Official Vulcan icons are available in the
[icon collection](https://github.com/The-Vulcan-Framework/the-vulcan-framework.github.io/tree/master/resources/graphics/icons).

The Vulcan framework icon consists of a stylized letter **V**
and three orange sparks.

All official component icons must follow a consistent visual language
and preserve the established color palette.

- Use official icons whenever available.
- Preserve the original geometry and proportions.
- Maintain consistent visual weight across component icons.
- Do not combine or modify individual icon elements.
- Do not introduce additional colors outside the approved palette.

### Square Icons

Square icons intended for avatars, repository images, and similar
applications must follow these specifications:

- ViewBox: `0 0 200 200`.
- Maximum content width: `180` units.
- Maximum content height: `180` units.
- Minimum outer margin: `10` units (5%).
- Horizontally and vertically centered content.
- Uniform scaling with preserved aspect ratio.
- Transparent background.

### Tight-Bounds Icons

Icons intended for inline usage, documentation headings, and
horizontal layouts may use a tightly fitted viewBox without
additional outer whitespace.

The original geometry and aspect ratio must remain unchanged.

## Typography

The official typeface of The Vulcan Framework is **Inter**.

| Usage | Font Family | Weight |
| --- | --- | --- |
| Primary wordmarks | Inter | 700 – Bold |
| Secondary wordmarks | Inter | 600 – Semi Bold |
| Headings | Inter | 600–700 |
| Body text | Inter | 400 – Regular |
| Captions | Inter | 400–500 |

Use a suitable sans-serif fallback when Inter is unavailable.

Maintain consistent typography, spacing, readability, and visual
hierarchy across all official materials.

Official SVG wordmarks must use outlined vector paths to preserve
their appearance independently of installed fonts.

## SVG Standards

SVG is the preferred format for official Vulcan logos, icons,
and scalable visual assets.

All official SVG assets must follow these standards:

- UTF-8 encoding.
- Valid XML and SVG markup.
- Explicit `viewBox` attribute.
- No fixed `width` or `height` attributes on the root element.
- Transparent background.
- Preserved aspect ratio.
- Accessible `title` element.
- `role="img"` and `aria-labelledby` attributes.
- Vector paths for all wordmark typography.
- No external font dependencies.
- No embedded scripts.
- No unnecessary metadata or editor-specific attributes.

Typography converted to vector paths must include an XML comment
documenting the original font family, weight, size, and letter spacing.

### Adaptive Colors

Adaptive SVG assets use the following CSS custom properties:

| Property | Default Value | Purpose |
| --- | --- | --- |
| `--vulcan-primary` | `#000000` / `#FFFFFF` | Primary color |
| `--vulcan-accent` | `#FF5722` | Accent color |

The `prefers-color-scheme` media feature controls automatic
light and dark mode adaptation.

Custom properties must preserve the approved brand palette
when used in official Vulcan materials.

### File Naming

Use lowercase file names and hyphens to separate words.

| File | Purpose |
| --- | --- |
| `vulcan.svg` | Adaptive variant |
| `vulcan-light.svg` | Static light mode variant |
| `vulcan-dark.svg` | Static dark mode variant |

The same naming convention applies to framework components,
product editions, and other official visual assets.

## Accessibility

All official visual materials should maintain sufficient contrast,
readability, and accessibility.

- Provide meaningful alternative text for informative images.
- Use empty alternative text (`alt=""`) for decorative images.
- Avoid relying solely on color to communicate information.
- Ensure visual assets remain recognizable at smaller sizes.
- Support both light and dark environments where applicable.

## Usage Examples

Official Vulcan visual assets may appear in:

- GitHub repositories and organization profiles.
- Documentation and technical guides.
- Official websites and applications.
- Software development tools.
- Presentations and conference materials.
- Educational resources.
- Marketing and promotional materials.
- Software integrations and compatibility references.

All usage remains subject to the applicable trademark policy
and licensing terms.

## Brand and Trademark

The Vulcan name, logos, icons, and associated visual identity
are subject to the applicable trademark and brand usage policies.

These guidelines do not independently grant permission to use
Vulcan trademarks or imply official affiliation, sponsorship,
or endorsement.

For additional information, refer to the
[Trademark Policy](./TRADEMARK.md).

## Contact

For questions regarding branding, permissions, visual assets,
or custom branding requirements, contact The Vulcan Framework.

**Email:** [danijel.galic@outlook.com](mailto:danijel.galic@outlook.com)