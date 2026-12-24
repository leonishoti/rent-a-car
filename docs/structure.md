# Structure

## Sitemap

The website is a single-page static website. The primary information architecture should follow this order:

1. Header
2. Main navigation
3. Homepage or hero section
4. Vehicle listings
5. About Us
6. Contact
7. Footer

All sections should use meaningful IDs so navigation links can move directly to the relevant content.

## Sections

### Header

The header introduces the website and contains the main navigation.

Recommended responsibilities:

- Display the brand name or website title.
- Provide links to the main page sections.
- Remain visible and readable at the supported viewport sizes.

### Hero or Homepage Section

The hero section provides a short introduction to the rental service.

Recommended content:

- A clear heading describing the service.
- A short supporting sentence or paragraph.
- Optional call-to-action links that lead to the listings or contact section.
- Optional featured image or decorative visual.

### Vehicle Listings Section

The vehicle listings section displays the available rental cars.

Recommended content:

- A section heading.
- An introductory sentence when useful.
- A responsive collection of vehicle cards.
- Each card with a name, image, and basic details.
- Consistent card dimensions and spacing.

### About Us Section

The About Us section explains the purpose and value of the rental service.

Recommended content:

- A descriptive heading.
- A short company description.
- Supporting highlights or key benefits.
- Optional supporting image.

### Contact Section

The contact section gives users a clear way to find company contact information.

Recommended content:

- A section heading.
- Phone number or email address when available.
- Physical address or location information when available.
- A clear and accessible way to start a phone or email action.

### Footer

The footer closes the page and may repeat essential information.

Recommended content:

- Brand name.
- Copyright or project information.
- Short navigation links.
- Contact summary if appropriate.

## Components

### Site Header

- Semantic `<header>` element.
- Brand or logo text.
- Navigation inside a `<nav>` element.
- Responsive layout changes through CSS only.

### Navigation

- Semantic link list.
- Descriptive link text.
- Anchor links to section IDs.
- Visible hover and keyboard focus states.

### Section Heading

- Logical heading level.
- Consistent spacing and alignment.
- Optional supporting text.

### Vehicle Card

- Semantic `<article>` or `<section>` element.
- Vehicle name heading.
- Vehicle image.
- Vehicle details as short text.
- Optional call-to-action link.
- Consistent image aspect ratio.
- Reusable card styles.

### Button or Link Component

- Clear and descriptive text.
- Shared primary and secondary button classes when needed.
- Visible hover and focus states.
- Adequate height and spacing for touch targets.

### About Information Block

- Heading and descriptive text.
- Optional image or highlight list.
- Responsive two-column or stacked layout.

### Contact Block

- Headed information group.
- Clear labels for telephone, email, and address.
- Semantic links for telephone and email details.

### Footer Block

- Semantic `<footer>` element.
- Organized text and links.
- Consistent color and spacing.

## Design System

### CSS Variables

Define reusable values in `:root`, such as:

```css
:root {
  --color-primary: /* primary brand color */;
  --color-secondary: /* secondary brand color */;
  --color-text: /* main text color */;
  --color-background: /* page background color */;
  --color-surface: /* card or panel background */;
  --spacing-sm: /* small spacing */;
  --spacing-md: /* medium spacing */;
  --spacing-lg: /* large spacing */;
  --border-radius-sm: /* small radius */;
  --border-radius-md: /* medium radius */;
  --font-family-base: /* base font stack */;
  --container-width: /* maximum content width */;
}
```

Actual variable names and values should match the implementation.

### Typography

- Use a readable base font stack.
- Use a logical heading scale.
- Preserve a comfortable line length.
- Use relative units where appropriate.
- Apply consistent emphasis to headings, labels, prices, and supporting text.

### Spacing

- Use variables for shared spacing values.
- Keep consistent gaps between sections.
- Keep consistent internal padding on cards and panels.
- Increase spacing gradually on wider layouts.

### Color

- Use a limited and consistent palette.
- Use high-contrast text combinations.
- Reserve bright or strong colors for important actions.
- Use neutral colors for large surfaces and borders.

### Grid and Layout

- Use CSS Grid or Flexbox for component layouts.
- Limit page content with a centered container.
- Use responsive columns instead of fixed widths.
- Allow components to stack on small screens.

### Borders and Corners

- Use consistent border styles and widths.
- Use the same radius scale for related components.
- Avoid excessive rounding.

### Images

- Use `width: 100%` and `height: auto` or controlled aspect ratios where needed.
- Avoid stretching or cropping important content unexpectedly.
- Keep image dimensions consistent within card layouts.

## File Organization

```text
index.html
assets/
  css/
  images/
docs/
  requirements.md
  structure.md
  plan.md
  testing.md
README.md
AGENTS.md
```