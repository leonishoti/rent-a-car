# AGENTS.md

## 1. Project Context

Rent a Car is a modern, responsive website for displaying rental vehicles and helping visitors explore available cars.

The project is a static front-end website. Its purpose is to provide clear navigation, organized vehicle listings, company information, and contact information without server-side functionality.

## 1.1 Main Goals

- Present rental vehicles in a clear and attractive layout.
- Make the website easy to use on mobile, tablet, and desktop devices.
- Keep the source code simple, organized, and easy to maintain.
- Use semantic HTML and clean, reusable CSS.
- Preserve accessibility and readable content.

## 2. Technology Stack

- HTML5
- CSS3
- No JavaScript
- No PHP
- No database
- No frameworks
- No package managers or build tools unless the project requirements change

Allowed files are primarily HTML and CSS. Do not introduce scripts or server-side code.

## 3. Documentation to Read

Before every task, read the project documentation:

- docs/requirements.md
- docs/structure.md
- docs/plan.md
- docs/testing.md

Also review the relevant existing files in `index.html`, `README.md`, and the `assets` directory before making changes.

If a documentation file is empty or incomplete, continue using the instructions in this file and do not invent requirements that conflict with the project goal.

## 4. Project Structure

- `index.html` is the main website entry point.
- `assets/css/` contains stylesheets.
- `assets/images/` contains image assets.
- `docs/` contains requirements, structure, implementation, and testing documentation.
- `README.md` describes the project and how to run it.
- `AGENTS.md` contains instructions for implementation work.

Keep related files organized and avoid placing CSS or assets in unrelated directories.

## 5. Coding Standards

### HTML

- Use semantic elements such as `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer`.
- Use headings in a logical order.
- Give images meaningful `alt` text, or an empty `alt` attribute when an image is decorative.
- Use descriptive labels and link text.
- Add `aria-label` only when it provides useful accessibility information.
- Keep HTML readable and properly indented.
- Avoid inline styles and unnecessary wrappers.
- Do not add JavaScript or interactive behavior that requires scripts.

### CSS

- Define reusable values in `:root` as CSS variables.
- Use clear and descriptive class names.
- Group selectors and declarations logically.
- Avoid duplicate rules and repeated values.
- Use reusable classes and shared components where appropriate.
- Prefer relative units and responsive layout techniques.
- Use comments only for sections or logic that need clarification.
- Keep formatting consistent throughout the stylesheet.

### Naming

- Use lowercase, descriptive, kebab-case class names.
- Use consistent names for components such as cards, navigation, sections, and buttons.
- Do not use generic names when a more descriptive name is available.

## 6. Responsive Design

The website must work correctly at the following minimum breakpoints:

- 375px: mobile layout
- 768px: tablet layout
- 1280px: desktop layout

Responsive implementations should:

- Prevent horizontal page overflow.
- Keep text readable.
- Preserve adequate spacing and line length.
- Adapt navigation and content grids.
- Ensure car cards, images, and buttons resize without overlapping.
- Use mobile-friendly spacing and accessible control sizes.

Test both the default layout and the available responsive states whenever a layout or CSS change is made.

## 7. Development Workflow

- Read the required documentation before starting.
- Inspect the relevant existing code before editing.
- Follow `plan.md` and complete one task at a time.
- Make precise, complete, and focused changes.
- Do not change unrelated files or introduce unrelated features.
- Preserve existing behavior unless the task explicitly requests a change.
- Use existing patterns, naming conventions, and file organization.
- Do not delete existing files.
- Do not overwrite unrelated work.
- Update directly related documentation when project behavior or structure changes.

Before starting implementation, identify:

- The exact task to complete.
- The files that may need to change.
- The smallest change that satisfies the task.
- Any existing style or structure that should be reused.

Complete implementation and verification before moving to another task.

## 8. Testing Requirements

Test all relevant changes at:

- 375px
- 768px
- 1280px

Use browser viewports or responsive browser tools. When tools are unavailable, review the CSS and document the limitation instead of claiming visual verification.

Check for:

- Horizontal overflow
- Missing or broken assets
- Incorrect heading hierarchy
- Broken navigation links
- Car listings that overlap or wrap incorrectly
- Poor spacing or alignment
- Images that are distorted or too large
- Text that becomes unreadable or too small
- Styles that conflict across breakpoints

## 9. Restrictions

The following are prohibited:

- JavaScript
- PHP
- Databases
- Front-end frameworks
- Server-side frameworks
- Runtime dependencies
- Package-manager setup for a static task
- Inline CSS used as a workaround
- Deleting existing project files
- Replacing the entire project when a focused edit is possible

## 10. Completion Checklist

Before completing a task, confirm:

- The requested content or feature is implemented.
- Only relevant files were changed.
- HTML remains semantic and valid.
- CSS variables are used for reusable values.
- The layout is responsive.
- There are no duplicate or conflicting styles.
- Changes are consistent with `plan.md`.
- The project was tested at 375px, 768px, and 1280px.
- Documentation was updated when required.