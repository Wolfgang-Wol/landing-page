# Landing Page

A responsive landing page built with plain HTML and CSS, based on a design mockup from The Odin Project.

## Sections

- **Header:** logo and three navigation links
- **Hero:** headline, subtext, "Sign up" button and image placeholder
- **Information:** heading with four captioned cards
- **Quote:** customer testimonial
- **Call to action:** banner with a "Sign up" button
- **Footer:** copyright line

## Getting started

No build step or installation is needed.

1. Put `index.html` and `style.css` in the same folder.
2. Open `index.html` in a web browser.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and content |
| `style.css` | Layout, colours, typography and responsive rules |
| `README.md` | This file |

## Customising

**Colours** are CSS variables in the `:root` block of `style.css`:

| Variable | Default | Used for |
| --- | --- | --- |
| `--dark` | `#1f2937` | Header, hero, footer and main text |
| `--blue` | `#3b82f6` | Buttons, card borders and call-to-action banner |
| `--gray` | `#e5e7eb` | Quote background |
| `--placeholder` | `#6d747f` | Image placeholder |
| `--light-text` | `#e5e7eb` | Navigation links and secondary text |
| `--white` | `#f9faf8` | Text on dark backgrounds |

**Hero image:** replace the placeholder `div` in `index.html` with:

```html
<img class="hero-image" src="your-image.jpg" alt="Describe your image">
```

Then add this to the end of `style.css`:

```css
img.hero-image {
  padding: 0;
  object-fit: cover;
}
```

**Links:** the logo, navigation links and both buttons point to `#`. Replace these with real addresses.

## Responsive layout

At widths of 800px and below, the hero and call-to-action stack vertically and the quote text gets smaller. The header links and cards wrap as space runs out.

## Font

[Roboto](https://fonts.google.com/specimen/Roboto) is loaded from Google Fonts. If it can't load, the page uses Roboto if installed, or the system font.

## Credits

Design based on a mockup from [The Odin Project](https://www.theodinproject.com/).
