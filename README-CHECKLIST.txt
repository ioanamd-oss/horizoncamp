HORIZON CAMP - WHAT TO DO BEFORE YOU SUBMIT
=======================================================

FILES IN THIS FOLDER
  index.html        the page itself (all the text lives here)
  css/style.css     colours, fonts, spacing
  js/main.js        makes the numbers count up
  images/           the pictures (SVG drawings)

STEP 1 - OPEN IT ON YOUR COMPUTER
  IMPORTANT: right-click the zip > Extract All FIRST. If you open index.html
  from inside the zip, the design files are missing and the page looks broken.
  Then open the extracted folder and Double-click index.html. It opens in your browser.
  Check it on your phone-size view too: press F12, click the little
  phone/tablet icon, and look at the page narrow.

STEP 2 - CHANGE THESE THINGS (open index.html in Notepad or VS Code,
         press Ctrl+F and search for the text below)
  a) Phone and email are already set. Only change them if you want to.
  c) href="#" on the social icons -> your own made-up or real profile links
  d) "Via del Lago 12, Val di Fassa, Dolomites, Italy" -> your own address if you change the place
  e) Dates, price, names: change them if you want. All text must stay YOURS.

STEP 3 - (OPTIONAL) USE REAL PHOTOS
  Do NOT use Pinterest images: they belong to other people (-30 points).
  Find free photos at unsplash.com, pexels.com or pixabay.com. Search for:
  summer camp cabins, log cabin forest, lake dock, campfire marshmallows,
  camp dining hall, bunk beds cabin, forest road. Save them into images/
  as small files (under 200 KB; squoosh.app shrinks them). In index.html,
  change e.g. src="images/lake.svg" to src="images/lake.jpg".
  For the big top picture, edit css/style.css: replace ../images/hero.svg
  with ../images/hero.jpg. Mention the photographer in the footer.

STEP 4 - (OPTIONAL) ADD A VIDEO
  Pick a free video on YouTube. Click Share > Embed and copy the code.
  Paste it just above the line <!-- GALLERY --> inside this wrapper:
    <section class="section"><div class="container ratio ratio-16x9">
      PASTE THE <iframe> HERE, and add loading="lazy" inside it
    </div></section>
  Only embed. Never upload a video file.

STEP 5 - PUBLISH ON GITHUB PAGES (no coding needed)
  1. Create a free account at github.com.
  2. Click + (top right) > New repository. Name it horizoncamp.
     Choose Public. Click Create repository.
  3. Click "uploading an existing file". Drag in the CONTENTS of the
     unzipped folder (index.html, css, js, images), not the zip.
     Click Commit changes.
  4. Settings > Pages. Under Branch pick main and /(root). Save.
  5. Wait 1-2 minutes. Refresh. Your link appears:
     https://YOURNAME.github.io/horizoncamp/
  6. Open that link and check it. Paste it in the assignment.

STEP 6 - TEST BEFORE SUBMITTING
  - Open the live link in Chrome, Firefox and Edge.
  - Speed: go to pagespeed.web.dev and paste your link.
  - Click every menu link and button.
  - Make sure the menu collapses on a narrow window.
  - If images are missing, check file names (lowercase, exact spelling).
