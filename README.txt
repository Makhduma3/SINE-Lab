SINE Lab website
Security, Intelligence, Networks & Edge · Trent University Durham GTA
=====================================================================

HOW TO OPEN
  Double-click index.html. It opens in any web browser.
  An internet connection is only needed for the fonts.

FOLDER
  index.html            all page content (text, team, gallery)
  css/style.css         colours, fonts and layout
  js/main.js            mobile menu, scroll effects, network node details, photo viewer
  js/beetle.js          the yellow beetle, its draggable house and the beetle cursor
  images/logo-shield.svg  MAIN LOGO: the shield emblem, used in the header and footer (also .png)
  images/logo-shield-icon.svg  simplified shield (S only): browser tab icon and phone icon (also .png)
  images/logo-header.svg  alternative wordmark (S + INE + LAB), not used on the page
  images/logo.svg       full wordmark with tagline, for light backgrounds (also logo.png)
  images/logo-dark.svg  full wordmark with tagline, for dark backgrounds (used in the footer)
  images/logo-badge.svg dark badge version for slides, posters and social media (also .png)
  images/logo-mark.svg  the "S" icon alone: browser tab icon and profile picture (also .png)
  images/logo-options/  alternative designs (shield original and hexagon)
  images/gallery/       lab photos
  images/team/          team headshots (placeholder.svg until photos are added)

ADD A TEAM PHOTO
  1. Save a square photo (at least 400 x 400 px) in images/team/, e.g. images/team/elma-mahbub.jpg
  2. In index.html, find that person's card and change
       src="images/team/placeholder.svg"   to   src="images/team/elma-mahbub.jpg"
  3. Fill in any [Research focus], [Name] or [Role] placeholders.

ADD A GALLERY PHOTO
  1. Copy it into images/gallery/ (about 1600 px on the long side is plenty).
  2. In index.html, copy one <li> ... </li> line in the Gallery section, change the
     image file, the alt text and the caption, and set data-index to the next number.
  3. Add class="g-wide" to the <li> for a landscape photo that should span two columns.




