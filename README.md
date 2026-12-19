# AL-KHAWARIZMI IT & Robotics — Membership Signup Website

Official signup and welcome page for the **AL-KHAWARIZMI IT & Robotics Club**.

Students can learn about the club, submit their membership application, and connect with the community through social media and WhatsApp.
## Live Demo

**[Visit the Live Website] https://alkhawarizmi-signup.netlify.app/**
## Features

* **Responsive CSS Grid Layout** — Organized desktop 5×5 grid layout that adapts cleanly to mobile screens.

* **Background Video & Dark Overlay** — Full-screen looping video backdrop (`ressource/background.mp4`) with a translucent dark overlay and glassmorphism cards for readability.

* **About Us Section** — Brief introduction to the club's focus on programming, AI, electronics, and robotics.

* **Membership Application Form** — Collects name, email, major, preferred team, and motivation via **Formspree**, with automatic redirect after submission.

* **Post-Signup Page** — Displays club social media links (GitHub, Instagram, LinkedIn, Email) and a direct link to the WhatsApp group.

* **Lightweight & Fast** — Built with pure HTML, CSS, and minimal vanilla JavaScript (no heavy frameworks).

## Project Structure

```
al-khawarizmi-signup/
├── index.htm             # Main landing page & membership signup form
├── registration.htm      # Post-signup / thank-you page (social links & WhatsApp)
├── style.css             # Styling, grid layout, glassmorphism & responsive rules
├── README.md             # Project documentation
└── ressource/
    ├── background.mp4    # Looping background video
    ├── logo.png          # Browser favicon
    ├── logo2.png         # Club logo
    ├── github.jpg        # GitHub icon
    ├── instagram.jpg     # Instagram icon
    ├── linkdin.jpg       # LinkedIn icon
    └── email.jpg         # Email icon

```

> **Tip:** Before deploying to GitHub Pages, consider renaming `index.htm` → `index.html` and `registration.htm` → `registration.html` (and updating any links/redirects to match).

## Getting Started

1. **Clone the repository**

   ```
   git clone https://github.com/alkhawarizmiclub/al-khawarizmi-signup.git
   cd al-khawarizmi-signup
   
   ```

2. **Open locally**
   Open `index.htm` directly in your browser, or run it with the **Live Server** extension in VS Code for the smoothest experience.

## Configuration

* **Form Backend (Formspree):**

  Update the `action` attribute on `<form>` with your Formspree endpoint:

  ```
  <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="member-form">
  
  ```

* **WhatsApp Group Link:**

  Replace the placeholder URL on the WhatsApp button in your thank-you page with the club's invite link:

  ```
  <a href="https://chat.whatsapp.com/YOUR_GROUP_LINK" target="_blank" rel="noopener noreferrer" class="whatsapp-btn">
      Join Our WhatsApp Group
  </a>
  
  ```

* **Media Paths:**

  Ensure all asset references point to the `ressource/` folder (e.g., `ressource/logo2.png`, `ressource/background.mp4`).

> **Note:** Formspree's free plan allows up to 50 submissions per month. If you expect more registrations, consider switching to Google Forms or Google Sheets (via Google Apps Script).

## Contact Us

* **GitHub:** [github.com/alkhawarizmiclub](https://github.com/alkhawarizmiclub)

* **Instagram:** [@alkhawarizmiclub](https://www.instagram.com/alkhawarizmiclub/)

* **LinkedIn:** [AL-KHAWARIZMI Club](https://ma.linkedin.com/company/alkhawarizmiclub)

* **Email:** [alkhawarizmi.club.fpk@gmail.com](mailto:alkhawarizmi.club.fpk@gmail.com)

© 2026 **AL-KHAWARIZMI IT & Robotics**. All rights reserved.
