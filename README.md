# Canyon & Coast Tacos

**Student:** Sergio Rodarte  
**Course:** CMPS 218: Publishing on the Web I — Fall 2026  
**Assignment:** Assignment 4 — Price Table, Pickup Form, and Responsive Layout

## Project overview

Canyon & Coast Tacos is a fictional Southern California-style taco restaurant. Assignment 4 expands the Assignment 3 site so a visitor can compare menu items in a table and make a practice pickup request. The site now has four pages (Home, Menu, About, Pickup) and a layout that adapts to phone screens. The business name, contact information, and prices are fictional, and all images are original SVG illustrations.

The visitor's path is: **Home → "Compare tacos and prices" → Menu table → "Plan a pickup" → Pickup form.**

## What changed from Assignment 3

### Global

| Step | What was done |
| --- | --- |
| 1. Working copy | The Assignment 3 folder was copied to `Assignment4`. `pickup.html` was made from a copy of the third page, with `<main>` cleared and its own `<title>` and heading. |
| 2. Wireframes | `wireframes/wireframes.png` shows all four pages with labeled header, nav, main, and footer. It marks the Menu table and its link to Pickup, the Pickup fields and button, and a phone version of the Menu page. |
| 3. Shared structure | Every page has one `<div id="wrapper">` around `header`, `nav`, `main`, and `footer`, in that order. The header has `id="top"`, and each footer has a **Back to top** link. |
| 4. Navigation | Every page has the same four relative links (`index.html`, `menu.html`, `about.html`, `pickup.html`) in `<nav aria-label="Main navigation">`. `aria-current="page"` marks the current page, which CSS underlines with a 3px border. |
| 5. Stylesheet and viewport | Every `<head>` links to `style.css` and has the viewport line once. |

### Home page and shared layout

- The heading, overview, Features list, and new **Compare tacos and prices** link (to `menu.html#taco-menu`) are in one `div`. That `div` and the image are the two children of `<section class="lead">`.
- Flexbox puts the text and image side by side on desktop. The Menu introduction uses the same `.lead` structure.
- The old float rule for these images was removed. The header logo now uses flexbox instead of a float.
- The Assignment 3 `min-width: 700px` on the wrapper was removed, because it would cause sideways scrolling on phones.
- At 640px or narrower, a media query stacks the text above the image, stacks the form fields, and wraps the nav links into two rows. It also shrinks the logo and title so the header fits.

### About page (third page)

The four Assignment 3 entries are kept. A **Plan a takeout pickup** link follows the "Dine In or Take Out" entry, and a **See the menu before you visit** link goes to the price table.

### Menu page

The description list was replaced with a comparison table (`id="taco-menu"`):

- **Caption:** "Tacos, sides, and drinks"
- **Columns:** Item, What's in it, Price
- **Rows:** six items, each with a row header (`th scope="row"`) and two data cells
- **Footer note:** one cell across all three columns: "Prices are for one item. Tacos come on handmade corn tortillas."

Even rows are shaded, the price column is right-aligned, and `.table-wrap` lets the table scroll inside its own area on small screens. A **Plan a pickup** link follows the table.

### Pickup page

- An `h2` and an introduction say this is a practice request and all three choices are required.
- The form (`id="pickup-form"`, `method="get"`, `action="pickup.html#preview"`) has:
  - **Order details:** a required **Menu item** dropdown that matches the six table rows (the first option has an empty value), and a required **Quantity** number field (min 1, max 6).
  - **Pickup window:** two required radio buttons, **Lunch** and **Dinner**, that share `name="window"`.
  - A **Preview pickup** button.
- The `#preview` section is hidden until the address ends in `#preview` (`#preview:target`).

Buttons, links, and form controls show a blue focus outline when reached with Tab.

## Testing

| Test | Expected result |
| --- | --- |
| Submit with no choices | The browser points to the first missing choice; the preview stays hidden. |
| Choose an item, enter 7, choose Lunch, submit | The quantity field reports a maximum of 6; the preview stays hidden. |
| Carne Asada Taco, quantity 2, Lunch | The page reloads at `pickup.html?item=carne-asada&qty=2&window=lunch#preview` and shows the preview box. |
| "Try another pickup" | Returns to the form. |
| Phone width (390px) | Nav wraps into two rows, the Menu photo moves below the introduction, Quantity moves below Menu item, and nothing scrolls sideways. |

The screenshots in `output/` were captured in Google Chrome (headless) at 1024px (desktop) and 390px (phone). The preview screenshot was taken by opening the valid-submission address above. The fonts in the screenshots may be fallbacks, because the capture machine did not have every font installed.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `menu.html` | Menu page with the comparison table |
| `about.html` | About Us page |
| `pickup.html` | Practice pickup form |
| `style.css` | Shared external style sheet |
| `images/` | Logo and illustrations (original SVGs) |
| `wireframes/wireframes.png` | Wireframes of all four pages, plus a phone layout |
| `output/` | Desktop and phone screenshots |
| `README.md` | Project report |

## Wireframe

![Wireframes](wireframes/wireframes.png)

## Website output

### Desktop (1024px)

![Home](output/index-desktop.png)
![Menu](output/menu-desktop.png)
![About](output/about-desktop.png)
![Pickup](output/pickup-desktop.png)
![Pickup preview after a valid request](output/pickup-preview.png)

### Phone (390px)

![Home on a phone](output/index-phone.png)
![Menu on a phone](output/menu-phone.png)
![Pickup on a phone](output/pickup-phone.png)

## Viewing the project

Extract the ZIP, keep the HTML files, `style.css`, and the `images` folder together, and open `index.html` in a web browser.
