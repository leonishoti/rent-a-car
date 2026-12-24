# Testing

## Test Scenarios

### TS-001: Initial Page Load

**Steps**

1. Open `index.html` directly in a browser.
2. Wait for the page to finish loading.
3. Observe the page title and visible content.

**Checks**

- The page loads without an error page or broken main content.
- The correct title appears in the browser tab.
- Main sections are present.
- Linked stylesheet rules are applied.

### TS-002: Live Server Page Load

**Steps**

1. Open the project in Visual Studio Code.
2. Start Live Server.
3. Open `index.html` through the generated local URL.

**Checks**

- The page loads successfully.
- CSS and images load correctly.
- The URL remains available while Live Server is running.

### TS-003: Mobile Layout

**Steps**

1. Set the browser viewport to 375px wide.
2. Reload the page.
3. Scroll through the full page.

**Checks**

- There is no horizontal page overflow.
- Text wraps and remains readable.
- Navigation is usable.
- Cards stack correctly.
- Images stay inside their containers.
- Buttons and links are not too small to tap.

### TS-004: Tablet Layout

**Steps**

1. Set the browser viewport to 768px wide.
2. Reload the page.
3. Review each section from top to bottom.

**Checks**

- The layout adapts without overlap.
- Navigation remains readable.
- Listings use an appropriate tablet column count.
- Images retain their proportions.
- Spacing is consistent.

### TS-005: Desktop Layout

**Steps**

1. Set the browser viewport to 1280px wide.
2. Reload the page.
3. Review the full page and each responsive component.

**Checks**

- Content is centered or has an appropriate maximum width.
- Listings use a suitable desktop grid.
- Sections do not look stretched or empty.
- Text lines remain readable.
- No desktop-only overflow appears.

### TS-006: Internal Navigation

**Steps**

1. Select each navigation link.
2. Confirm that the browser moves to the intended section.
3. Return to the top and repeat if needed.

**Checks**

- Every link has a valid matching section ID.
- No navigation link is missing or broken.
- The destination section is visible after activation.

### TS-007: Vehicle Listings

**Steps**

1. Review every vehicle card.
2. Resize the viewport at 375px, 768px, and 1280px.

**Checks**

- Every card has a vehicle name or category.
- Images load and are not distorted.
- Details are readable.
- Cards do not overlap.
- Cards wrap or change columns at each breakpoint.

### TS-008: Keyboard Navigation

**Steps**

1. Load the page.
2. Use the Tab key to move through links.
3. Observe focus indicators.
4. Activate internal navigation links with Enter.

**Checks**

- Every interactive link is reachable.
- Focus indicators are visible.
- Tab order follows the visual layout.
- Activated links move to the correct section.

### TS-009: Heading and Semantic Structure

**Steps**

1. Review the HTML structure.
2. Use a browser or document outline tool if available.
3. Check heading levels and landmarks.

**Checks**

- The page has one primary `<h1>`.
- Other headings follow a logical hierarchy.
- Header, navigation, main, section, and footer landmarks are used appropriately.
- No heading level is skipped without reason.

### TS-010: Image Assets

**Steps**

1. Load the page.
2. Inspect every visible image.
3. Resize the browser window.

**Checks**

- All images load successfully.
- Decorative and content images are clearly identified by alternative text.
- No broken image icon is visible.
- Images retain useful proportions.

### TS-011: Text and Contrast

**Steps**

1. Review headings, paragraphs, labels, and links.
2. Check text over light and dark backgrounds.

**Checks**

- Text has sufficient contrast.
- Text remains readable at 375px.
- No text is cut off or overlapped.
- Important actions are visually distinct.

### TS-012: Page Overflow

**Steps**

1. Set the viewport to 375px.
2. Scroll vertically and horizontally.
3. Repeat at 768px and 1280px.

**Checks**

- Vertical scrolling works normally.
- Horizontal scrolling is not required.
- No element is clipped by the viewport.
- Wide content wraps or scales.

## Expected Results

| Test ID | Expected Result |
| --- | --- |
| TS-001 | `index.html` loads correctly and the stylesheet applies. |
| TS-002 | Live Server displays the complete website and assets. |
| TS-003 | The mobile layout stacks content and remains free of overflow. |
| TS-004 | The tablet layout adapts navigation and listing columns correctly. |
| TS-005 | The desktop layout uses available width without overlap or overflow. |
| TS-006 | Every navigation link reaches the correct section. |
| TS-007 | Vehicle cards remain consistent, readable, and usable at all widths. |
| TS-008 | Keyboard users can reach links and see clear focus states. |
| TS-009 | Semantic structure and headings are logical and valid. |
| TS-010 | Images load with appropriate alternative text. |
| TS-011 | Text and links remain readable and understandable. |
| TS-012 | The page has no unwanted horizontal overflow. |

## Actual Results

Actual results must be completed after implementation and testing.

| Test ID | Status | Notes |
| --- | --- | --- |
| TS-001 | Pending | |
| TS-002 | Pending | |
| TS-003 | Pending | |
| TS-004 | Pending | |
| TS-005 | Pending | |
| TS-006 | Pending | |
| TS-007 | Pending | |
| TS-008 | Pending | |
| TS-009 | Pending | |
| TS-010 | Pending | |
| TS-011 | Pending | |
| TS-012 | Pending | |

### Test Completion Criteria

- All required breakpoints have been checked.
- No broken navigation or asset links remain.
- No unintended horizontal overflow is present.
- Vehicle cards remain readable and do not overlap.
- Semantic and keyboard checks have been completed.
- Any known limitation is documented clearly.