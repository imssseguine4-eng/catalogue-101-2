# Il Risparmio Essenziale Blog

This repository contains the static HTML and CSS files for Il Risparmio Essenziale ("The Essential Saving"), a clean and minimalist companion blog for the main `cataloguethisweek.com` website. The site is designed to be lightweight, fast, SEO-friendly, and fully responsive, built entirely without JavaScript.

## Project Overview

The blog's purpose is to tell the story of smart shopping. It frames the act of saving money not just as a chore, but as a thoughtful narrative of providing for one's family and making intentional choices. It supports the main `cataloguethisweek.com` platform by driving organic traffic through engaging, story-driven content.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** Italian
*   **Theme:** Minimalist Clean (Utilizing a simple palette of white, light grays, and a single blue accent color for clarity and focus)
*   **Font:** Inter (A clean, modern sans-serif font from Google Fonts, chosen for its excellent readability)
*   **Tone of Voice:** Storytelling / Narrative

This results in a blog with a calm, focused, and elegant feel that allows the content to take center stage, making the topic of grocery savings an inspiring and thoughtful journey.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the minimalist theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid to adapt to all screen sizes.
*   **Dependencies:** The only external resource is the "Inter" font fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                  # Homepage - Lists recent article stories
├── offers.html                 # Offers landing page by country
├── about.html                  # About Us page
├── contact.html                # Contact page
├── styles.css                  # All CSS styles for the website
├── article-kroger-us.html      # Article for Kroger (US)
├── article-tesco-uk.html       # Article for Tesco (UK)
├── article-aldi-de.html        # Article for ALDI (Germany)
├── article-walmart-ca.html     # Article for Walmart (Canada)
├── article-woolworths-au.html  # Article for Woolworths (Australia)
├── article-pick-n-pay-za.html  # Article for Pick n Pay (South Africa)
└── README.md                   # This documentation file
```

### How to Add a New Article

Adding new content is straightforward. Follow these steps:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-story.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-kroger-us.html`) and paste it into your new file. This ensures the structure and styling are consistent.
3.  **Update Head Content:** In the `<head>` section of the new file, update the `<title>` and `<meta>` description/keywords tags in Italian to reflect the new article's topic.
4.  **Update Article Header:** Change the `<h1>` to the new article's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word article in Italian, maintaining the storytelling and narrative tone.
6.  **Update Sidebars:** Update the "Storie Correlate" (Related Stories) list in your new article's sidebar. It is also best practice to add a link to your new article in the sidebars of the *other* existing articles to improve internal linking.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Ultime Storie" section. Update the link, title, and excerpt to point to your new article file.