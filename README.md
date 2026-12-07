# ChapterOne – Online Book Store

A clean, responsive, single-page online bookstore website built strictly with **HTML5** and **CSS3** for the **Web Development – Individual Mini Project**.

## Project Overview

**ChapterOne** showcases a student-friendly online book catalog featuring a sticky navigation bar, curated book categories, six bestselling books with custom-designed cover art, a student discount banner, a structured price comparison table, customer reviews, and an HTML5-validated book request form.

## Repository Structure

```text
ChapterOne-Online-Book-Store/
├── index.html                                  # Complete semantic HTML5 source code
├── style.css                                   # Complete CSS3 stylesheet & responsive rules
├── README.md                                   # Project overview, setup, and screenshots
├── Project_Documentation.pdf                   # Formal mini-project documentation
├── .gitignore                                  # Standard OS & editor ignore rules
├── images/                                     # Website image assets
│   ├── hero-books.jpg                          # Bookstore interior hero image
│   ├── book1.jpg                               # Atomic Habits cover art
│   ├── book2.jpg                               # The Psychology of Money cover art
│   ├── book3.jpg                               # The Alchemist cover art
│   ├── book4.jpg                               # Clean Code cover art
│   ├── book5.jpg                               # Deep Work cover art
│   └── book6.jpg                               # Sapiens cover art
└── screenshots/                                # Rendered website screenshots (4 views)
    ├── screenshot-1-hero-categories.png        # Navbar, hero section & 4 categories
    ├── screenshot-2-bestselling-books.png      # Full 6-book bestsellers grid
    ├── screenshot-3-offer-pricelist-reviews.png # Offer banner, price table & reviews
    └── screenshot-4-contact-footer.png         # Contact / request form & footer
```

## Key Features

- **Semantic HTML5 Structure:** Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<table>`, `<blockquote>`, `<form>`, and `<footer>`.
- **Sticky Navigation & Smooth Scrolling:** Fixed-top bar with active hover underlines and smooth anchor links (`Home`, `Categories`, `Bestsellers`, `Price List`, `Reviews`, `Contact`).
- **Custom Book Covers & Hero Photography:** High-resolution local images rendered with `object-fit: cover` and preserved `3:4` cover proportions.
- **Bestselling Books Grid:** Uniform-height Flexbox cards with genre badges, authors, prices in ₹, and aligned "Order Now" buttons.
- **Quick Price List Table:** Clean striped semantic `<table>` with right-aligned prices and availability badges.
- **Contact / Book Request Form:** Includes HTML5 validation (`required`, `type="email"`), a category `<select>` dropdown, `<textarea>`, and Submit / Clear buttons.
- **Responsive Design:** Pure CSS3 media queries supporting desktop (`> 992px`), tablet (`<= 992px`), and mobile (`<= 768px`) screens.
- **100% Offline Ready:** Zero JavaScript and zero external CDN links required.

## Screenshots

### 1. Header, Hero & Book Categories
![Hero and Categories](screenshots/screenshot-1-hero-categories.png)

### 2. Bestselling Books Catalog
![Bestselling Books](screenshots/screenshot-2-bestselling-books.png)

### 3. Student Offer Banner, Price List & Reviews
![Offer Banner, Price List, and Reviews](screenshots/screenshot-3-offer-pricelist-reviews.png)

### 4. Contact / Book Request Form & Footer
![Contact Form and Footer](screenshots/screenshot-4-contact-footer.png)

## How to Run Locally

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open the project folder:
   ```bash
   cd <your-repo-name>
   ```
3. Double-click `index.html` to open it in any web browser (Chrome, Edge, Firefox, or Safari).

## Technologies Used

- **HTML5** – Semantic layout, forms, tables, and accessibility attributes
- **CSS3** – Custom properties (`:root`), Flexbox, box model, transitions, hover/focus states, and media queries

## Documentation

Complete project documentation (Project Title, Objective, Introduction, Brief Description, Key Features, Limitations, Future Work, and Conclusion) is included in [`Project_Documentation.pdf`](Project_Documentation.pdf).

## Author

- **Name:** [Your Name]
- **Roll Number:** [Your Roll Number]
- **Department / Institution:** [Department Name], [Institution Name]
- **Course:** Web Development – Individual Mini Project
