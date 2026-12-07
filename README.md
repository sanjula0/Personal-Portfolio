# Vidumini Sanjula - Portfolio Website

A responsive, single-page personal portfolio for **Vidumini Sanjula**, a UI/UX designer and web developer from Sri Lanka. It is built with plain HTML, CSS and a little vanilla JavaScript, so there is no build step and no dependencies to install.

## Features

- **Single-page layout** with smooth in-page navigation: Home, About, Services, Portfolio and Contact.
- **Tabbed About section** with Skills, Experience and Education.
- **Services cards** for Web Design, UI/UX Design and App Design.
- **Portfolio grid** with hover overlays that describe each project.
- **Contact form** that saves messages to a Google Sheet through Google Apps Script.
- **Downloadable CV** (PDF).
- **Responsive design** with a slide-out mobile menu for screens up to 600px wide.
- **Icons** from Font Awesome.

## Project structure

```
sanjula/
├── index.html        # Page markup and inline JavaScript
├── style.css         # All styles, including the mobile media query
├── README.md
└── Images/
    ├── logo.png
    ├── user.jpg              # About section photo
    ├── background.png        # Header background (desktop)
    ├── phone-background.png  # Header background (mobile)
    ├── work-1.png            # Portfolio images
    ├── work-2.jpg
    ├── work-3.webp
    └── my-cv.pdf             # CV linked from the Contact section
```

## Getting started

1. Download or clone the project.
2. Open `index.html` in any modern browser.

To serve it locally instead:

```bash
cd sanjula
python3 -m http.server 8000
# then visit http://localhost:8000
```

An internet connection is needed to load the Font Awesome icons.

## Customization

| What to change | Where |
| --- | --- |
| Name, headline, bio | The `#header` and `#about` sections in `index.html` |
| Skills, experience, education | The `.tab-contents` blocks in `#about` |
| Services | The `.services-list` block in `#services` |
| Portfolio projects | The `.work` blocks in `#portfolio`, plus the images in `Images/` |
| Contact details and social links | The `#contact` section |
| CV | Replace `Images/my-cv.pdf` (keep the filename, or update the link) |
| Colors and layout | `style.css` |

### Setting up the contact form

The form posts to a Google Apps Script web app that writes to a Google Sheet. To connect your own:

1. Create a Google Sheet with the column headers `Name`, `Email` and `Message`.
2. Open **Extensions → Apps Script** and add a script that appends each submitted form value to the sheet.
3. Deploy it as a **Web app** with access set to "Anyone".
4. Replace the `scriptURL` value in the last `<script>` block of `index.html` with your web app URL.

## Tech stack

- HTML5
- CSS3 (responsive media queries; the font stack is Poppins with a sans-serif fallback, and Poppins is not loaded from a font host)
- Vanilla JavaScript (tab switching, mobile menu, form submission)
- [Font Awesome](https://fontawesome.com/) for icons
- Google Apps Script for form handling

## Known issues and to-do

- The "Learn more" links, "See more" button and portfolio link icons point to `#`.
- The Twitter, Instagram and LinkedIn icons have empty links.
- All three portfolio cards share the same placeholder description.
- Typos to fix: "Downloard" appears in the CV button and the project text, and "web Design" needs a capital W.
- The images have no `alt` text, which hurts accessibility.

## Credits

Designed and developed by Vidumini Sanjula. The layout follows the Easy Tutorials portfolio website tutorial.

## License

All rights reserved by the author unless a license is added. Add a `LICENSE` file if you want others to reuse the code.
