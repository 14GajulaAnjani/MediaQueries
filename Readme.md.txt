Laundry Services 

A clean and responsive landing page for a laundry services business, built with plain HTML and CSS. No frameworks or dependencies required.


Project Structure

laundry-services/
    index.html      - Main HTML file
    style.css       - Stylesheet
    README.md       - Project documentation


Features

- Sticky Navbar with logo, navigation links, and a username badge that stays visible on scroll.
- Hero Section with headline, description, call-to-action button, and a hero image side by side.
- Fully Responsive layout that adapts across desktop, tablet, and mobile viewports.
- CSS Variables for centralized theming via root variables for easy color and style updates.
- No Dependencies - pure HTML and CSS, zero JavaScript, zero build tools.


Getting Started

1. Clone or download the project files.
2. Open index.html in any modern browser.

To serve locally with Python run:
python -m http.server 8000
Then visit http://localhost:8000


Theming

All design tokens are defined in root inside style.css.

Variable          Default Value    Purpose
--primary         #2563eb          Primary blue for buttons and links
--primary-light   #3b82f6          Lighter blue for hover and borders
--text-dark       #1e293b          Main body text
--text-muted      #64748b          Secondary and muted text
--bg              #ffffff          Page background
--radius          40px             Button border radius

To retheme the page simply update these values in style.css.


Responsive Breakpoints

Above 1024px       Full desktop layout with side by side hero
768px to 1024px    Tablet layout with reduced padding and font sizes
Below 767px        Mobile layout with stacked hero, hidden nav links, and full width button


Customization

To replace the hero image swap the src in index.html:
img src="your-image-url.jpg" alt="Laundry"

To update navigation links edit the nav-links section in index.html.

To change the button text or link find btn-primary in index.html and update the href and text.

