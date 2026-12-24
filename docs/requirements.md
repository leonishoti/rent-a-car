# Requirements

## Project Goals

- Create a clear, modern, and responsive Rent a Car website.
- Help visitors quickly understand the rental service and available vehicle options.
- Present vehicle listings in a consistent and visually organized format.
- Make navigation simple across mobile, tablet, and desktop devices.
- Use semantic HTML5 and maintainable CSS3.
- Keep the project dependency-free and easy to run locally.
- Avoid JavaScript, PHP, databases, frameworks, package managers, and build tools.

The project should remain a static informational website. It should not depend on a server-side language or external runtime.

## Target Users

### Primary Users

- People looking to rent a car for travel, business, or daily transportation.
- Visitors comparing available vehicles, categories, and basic vehicle details.
- Mobile users who need a quick and readable overview of the rental options.

### Secondary Users

- Customers looking for company contact or location information.
- Visitors trying to understand the rental company and its services.
- Desktop users who want to review multiple vehicles efficiently.

The content should use clear language and avoid technical terms that could make the website difficult to understand.

## Website Requirements

### General

- The entry point must be `index.html`.
- The page must use semantic HTML elements.
- The page title must be descriptive.
- The main content must have one clear `<h1>` heading.
- Headings must follow a logical hierarchy.
- All text must remain readable on the supported screen sizes.
- The page must not require JavaScript to display or navigate.
- The website must run by opening `index.html` directly in a browser or through a local server.

### Navigation

- The website must include clear navigation links.
- Navigation links must lead to real sections on the page.
- The navigation must remain usable on mobile screens.
- Active, hover, and focus states should be visually identifiable.
- Keyboard users must be able to reach and activate navigation links.

### Car Listings

- The website must display rental vehicles in organized cards or listing blocks.
- Each listing should present a clear vehicle name or category.
- Listing cards should use consistent spacing and typography.
- Vehicle images should have descriptive alternative text.
- Decorative images should use an empty `alt` attribute.
- Listings must not overlap or extend beyond the viewport.
- At least the following vehicle categories or groups may be included:
  - Economy cars
  - Compact or family cars
  - SUVs
  - Luxury vehicles
  - Sports or premium vehicles

### About Section

- The website must include an About Us section.
- The section must describe the rental service and company purpose.
- The content must be concise and easy to scan.

### Contact Section

- The website must include contact information or a contact section.
- Contact details must be presented clearly.
- Telephone, email, or address links must use appropriate link formats when included.
- The contact section must remain readable on small screens.

### Images and Assets

- Store images in `assets/images/`.
- Store CSS stylesheets in `assets/css/`.
- Use optimized images suitable for web display.
- Avoid oversized or distorted images.
- All content images must use the `<img>` element with an appropriate `alt` attribute.
- Missing assets must not leave broken image placeholders.

### Accessibility

- Use descriptive link text rather than unclear labels such as "click here."
- Maintain visible keyboard focus indicators.
- Use sufficient color contrast.
- Do not convey information by color alone.
- Use semantic landmarks such as `header`, `nav`, `main`, `section`, and `footer`.
- Keep form labels or interactive control labels descriptive if controls are added.
- Do not rely on motion or animations to communicate important information.

## Design Requirements

### Visual Style

- Use a modern, clean, and professional visual style.
- Keep colors consistent across headings, links, buttons, borders, and backgrounds.
- Use readable font sizes and appropriate line spacing.
- Preserve enough spacing between cards, sections, and navigation elements.
- Avoid excessive shadows, gradients, or decorative effects.
- Keep the design aligned with a car rental business.

### CSS Variables

- Define reusable design values in `:root`.
- Variables should include shared values for:
  - Primary and secondary colors
  - Text and background colors
  - Spacing
  - Border radius
  - Font families
  - Breakpoint-related values when CSS supports them

### Responsive Behavior

- The website must be usable at 375px, 768px, and 1280px widths.
- Mobile content must not require horizontal scrolling.
- Navigation should adapt to the available width.
- Car listings should move between one, two, or multiple columns as the viewport grows.
- Images must scale within their containers.
- Buttons and links must have accessible size and spacing.

### Breakpoints

- 375px: mobile layout
- 768px: tablet layout
- 1280px: desktop layout

Intermediate widths must also remain readable and avoid overlapping elements.

### Performance and Maintenance

- Keep HTML and CSS organized and easy to read.
- Avoid duplicate CSS rules.
- Reuse classes and component styles.
- Avoid inline styles.
- Keep files in their designated directories.
- Do not add dependencies unless project requirements are formally changed.