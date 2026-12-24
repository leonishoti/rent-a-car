# Rent a Car

A modern and responsive website for displaying rental cars and helping visitors explore available vehicles.

The project is designed as a simple front-end website with clear navigation, organized car listings, useful business information, and a responsive layout for desktop, tablet, and mobile devices.

## Table of Contents

- [Overview](#overview)
- [Technologies](#technologies)
- [Features](#features)
- [Pages and Sections](#pages-and-sections)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Responsive Design](#responsive-design)
- [Testing](#testing)
- [Project Status](#project-status)

## Overview

Rent a Car provides visitors with an accessible way to browse rental vehicle options and learn more about the rental service. The website uses a clean visual structure and separates content into clear sections so that users can quickly find cars, information, and contact details.

The implementation focuses on HTML5 and CSS3 only. The project does not use JavaScript, PHP, databases, frameworks, or external build tools.

## Technologies

- HTML5 for semantic page structure
- CSS3 for layout, styling, and responsive behavior
- CSS variables for consistent colors, spacing, and shared design values
- Responsive CSS techniques for multiple screen sizes

## Features

- A welcoming homepage introduction
- Clear navigation between website sections
- Organized car listing cards
- Information about the rental company
- A contact section for visitor inquiries
- Responsive layouts for phones, tablets, and desktops
- Semantic HTML elements for improved structure and accessibility
- Clean and maintainable CSS with reusable styles

## Pages and Sections

### Homepage

The homepage introduces the Rent a Car service and provides a starting point for visitors to explore the website.

### Navigation

The navigation menu allows users to move between the main areas of the page and find relevant information quickly.

### Car Listings

The car listings section presents the available rental vehicles in an organized and visually consistent format.

### About Us

The About Us section describes the company and the service it provides.

### Contact

The contact section gives visitors access to the company details or methods for making an inquiry.

## Project Structure

```text
rent-a-car/
├── index.html
├── README.md
├── AGENTS.md
├── assets/
│   ├── css/
│   └── images/
└── docs/
    ├── requirements.md
    ├── structure.md
    ├── plan.md
    └── testing.md
```

The `index.html` file contains the main website content. Styles and supporting assets should remain organized in the `assets` directory, while project requirements and planning documents are stored in `docs`.

## Getting Started

Open `index.html` in your browser or use VS Code Live Server.

### Open Directly

1. Download or clone the repository.
2. Open the project folder.
3. Double-click `index.html` or open it with a browser.

### Open with VS Code Live Server

1. Open the project in Visual Studio Code.
2. Install the Live Server extension if it is not already installed.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

No package installation or build step is required.

## Responsive Design

The layout is planned for the following display sizes:

- Mobile: 375px
- Tablet: 768px
- Desktop: 1280px

Styles should adapt the navigation, text, images, and car listing layout to keep the website readable and usable on every screen.

## Testing

Before completing changes, verify the website at:

- 375px for mobile devices
- 768px for tablets
- 1280px for desktop screens

Testing should include:

- Checking that content remains readable
- Confirming that navigation works
- Making sure car listings are correctly displayed
- Reviewing spacing and alignment
- Confirming that images and sections do not overflow the viewport
- Checking the layout in more than one modern browser when possible

## Project Status

The project currently includes:

- Project setup
- Homepage
- Car listings
- Responsive design
- Testing

Future updates should remain consistent with the existing HTML-only and CSS-only design.