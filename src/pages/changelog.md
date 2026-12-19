---
layout: ../layouts/page.astro
title: Changelog
last_modified_at: 2026-12-19
---

## 2026-12-19

### Modified

- Went behind Cloudflare
- Updated Head to add Micropub support

## 2026-11-22

### Added

- Created about.md as part of [About Spec](https://aboutspec.org/)
- Created contact.vcf as part of [Contact Spec](https://contactspec.org/)

### Modified

- Moved the blogroll XML as part of [Follow Spec](https://followspec.org/)

## 2026-11-07

### Modified

- Updated Blog Image to use the Astro component.

## 2026-10-18

### Modified

- Started moving React into site

## 2026-10-17

### Added

- Linkedin redirect

### Modified

- Fixed issue with Atom feed
- Updated aria-checked on dark mode picker
- Moved Vue site
- Used some of Astro's tricks to optimise images

## 2026-10-11

### Added

- Moved the Vue site inside the Astro site

## 2026-10-08

### Added

- Notes index page and updated the link in the feeds page

### Modified

- Updated link in notes RSS feed
- Fixed blog links in NavBar
- Cut link to tags in Notes
- Fixed tag link in Movies pages to point at Movies
- Fixed Code block's CSS
- Sorted out footer icons
- Attempt redirection

## 2026-10-07

### Added

- Proper Sitemap HTML page
- Tags page

### Modified

- Replace Jekyll with Astro
- Used Pagefind to run the Search

### Removed

- XSLT pages

## 2026-09-11

### Modified

- Updated JS keyboard to make the keyboard code better
- Various ESLint fixes

### Removed

- Removed the original navBar component

## 2026-08-29

### Modified

- Updated ESLint and reran it
- Updated the JS for the Colour Grid game

## 2026-08-22

### Modified

- Updated Robots.txt
- Updated Light/Dark mode toggle. I read [Lea Verou's blog post about using a two state toggle](https://lea.verou.me/blog/2026/dark-mode-toggles/).
- Made the NavBar Home/End code a bit more efficient

## 2026-08-15

### Modified

- Fixed issue with Wordle stats

## 2026-08-02

### Added

- [AI page](/AI)

### Modified

- Added new tab CSS
- Update robots.txt
- Added disallow training meta tag
- Added tags to H-feed

## 2026-07-19

### Modified

- Updated Robots.txt
- Updated Wordle stats to only show the last 10 games

## 2026-06-13

### Added

- H-Feed on home page.

### Modified

- Fixed issue with NavBar in Edge and Chrome on Mobile, where the links weren't being clicked due to the hover animation.
- Updated H-Card.

## 2026-06-07

### Modified

- Updated Post layout to sort out the in reply to
- Updated Post layout to add next/previous posts

## 2026-04-12

### Modified

- Updated post layout for syndication

## 2026-04-05

### Added

- [Like button using iine.to](https://iine.to/).

### Modified

- Added missing category to CSS
- Updated [NavBar to use Popovers](https://modern-css.com/dropdown-menus-without-javascript-toggles/) rather than the CSS only way (who knows what it will use next!). Some of the JavaScript I have left to do the aria-expands and some keyboard shortcuts (Home and End buttons).
- Updated colour theme, [sometimes following this guide on OKLCH](https://manuel-strehl.de/easy_theming_with_oklch).
- Fixed HTML of the survey form.

## 2026-03-29

### Modified

- Updated post layout to support the Rogue Trader review

## 2026-03-15

### Added

- New blog post and movie review
- [Human JSON support](https://robida.net/entries/2026/03/08/the-humanjson-protocol)

## 2026-03-08

### Modified

- Update robots

## 2026-02-22

### Added

- First movie review

## 2026-02-07

### Modified

- Fetch priority high and add missing image dimensions

## 2026-02-01

### Added

- [Human Badge](https://cadence.moe/blog/2024-10-05-created-by-a-human-badges)

### Modified

- Sorted out SVGs
- Added links on Whodle and Wordle pages

## 2026-01-18

### Added

- [Admin dashboard from Odin Project](/odinProject/adminDashboard.html)
- [Battleship from Odin Project](/odinProject/battleship.html)
- [Calculator from Odin Project](/odinProject/calculator.html)
- [Home Page from Odin Project](/odinProject/homePage.html)
- [Library from Odin Project](/odinProject/library.html)
- [Recipes from Odin Project](/odinProject/recipes.html)
- [Product Landing Page from Odin Project](/odinProject/productLandingPage.html)
- [Restaurant Page from Odin Project](/odinProject/restaurantPage/index.html)
- [Signup page from Odin Project](/odinProject/signup.html)
- [TODOs page from Odin Project](/odinProject/todos.html)
- [Moved index page](/odinProject/)

## Modified

- Updated NavBar

## 2026-01-01

### Added

- Posts index page.

### Modified

- Updated H-Entry to move the URL to the date.
- Updated XSLT to put the URL on the date.
- Fixed Space Marine post so it doesn't break XML.
- Fixed Whodle stats for max streak.
- Limited posts on home page to first 10.

## 2025-12-31

### Added

- Skip link [from Morgan Web Dev](https://www.morganwebdev.org/posts/skip-link/)
- [Whodle stats](/whodle)

### Modified

- Merged Print Stylesheet into the main stylesheet
- On React sub-site converted a load of pictures into WebP
- Updated Basket on the fake shop for front end mentors challenge
- Added in reply to ability on post layout
- Modified Post layout to accept image maps and WebP images. For [my Space Marine post](/notes/2025-12-31-Space-Marines.html)
- Limited posts in NavBar to the last 10.

## 2025-12-13

### Added

- RSS validation badge
- NFT preview component

### Modified

- Added social image to QR code

## 2025-12-07

### Modifed

- Fixed issues with RSS feed and added to Feeds page
- Fixed issues with Feed Validator and HTML validator

## 2025-11-30

### Added

- RSS feed

### Modified

- Swapped Jekyll SEO for own version
- Updated photo front matter
- Fixed some of the HTML validation errors

## 2025-11-27

### Added

- [Converter to/from Base64 and atto-light-years](/pages/converter.html)

## 2025-11-25

### Added

- Frontend Mentor Profile card
- Blank layout

### Modified

- Updated Robots.txt
- Added rule for custom CSS

## 2025-11-16

### Added

- [.well-known/avatar.json](/.well-known/avatar.json) idea from [shakspr.mobi](https://shkspr.mobi/blog/2025/10/alpha-launch-well-known-avatar-feedback-wanted/).

### Modified

- Updated NavBar to use the [menu element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/menu) rather than UL.
- Updated triangle on the navbar to change with the UI mode too.

## 2025-10-29

### Modified

- Added the bundle command to NPM Scripts
- Fixed Twitter image
- Fixed button CSS
- Updated Robots.txt

## 2025-10-19

### Modified

- Fixed issue with BuildWordleStats
- Updated Wordle Stats

## 2025-10-05

### Modified

- Updated Wordle stats
- Updated Robots.txt
- Added Twitter don't track
- Added Facebook instant articles support. From [github.com/joshbuchea/HEAD](https://github.com/joshbuchea/HEAD)

## 2025-09-14

### Added

- Agents.md from [rossabaker's no-agents](https://codeberg.org/rossabaker/no-agents.md/).
- LLMS.txt from [llms txt.org](https://llmstxt.org/).
- Social.org from [org social](https://github.com/tanrax/org-social/)

## 2025-08-25

### Added

- HTAccess file. Using [Evil Genius's tutorial on writing them to block bots](https://evilgeniuschronicles.org/posts/2024/04/15/blockin-bots-with-eleventy/)

### Modified

- Lazy load bottom images
- Fixed Exorcism image
- Fixed issue with snow
- Fixed duplicated CSS properties
- Made the main image fetch priority high
- Update Wordle stats
- Converted Wordle stats to run through command line
- Try to stop impossible moves on Snake game
- Try to sort out the pong game for mobile

## 2025-08-03

### Modified

- Updated Robots.txt
- Updated Wordle Stats

## 2025-07-20

### Added

- Story support

### Modified

- Switched off web-mentions

## 2025-07-06

### Added

- Wordle page

### Modified

- Colour Grid game, fixed buttons' CSS

## 2025-06-29

### Added

- Bookmarks page

## 2025-06-21

### Modified

- Updated changelog permalink to match navigation
- Fixed typo in blogroll link
- Updated NavBar to put in the Aria current pages and to make the code more dynamic from data

## 2025-06-21

### Added

- Print Stylesheet
- [AI.txt](https://site.spawning.ai/spawning-ai-txt)

### Modified

- Robots.txt

## 2025-06-07

### Modified

- Robots.txt
- NavBar, I finally decided to listen to [why you shouldn't use details as a menu](https://melsumner.github.io/details-as-a-menu). I followed the guide on [CSS only accessible nav menu](https://moderncss.dev/css-only-accessible-dropdown-navigation-menu/) and the [Aria guide on menus](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/). And tried to fill in the many gaps in the two.

## 2025-06-01

### Added

- Blogroll

### Modified

- Added Subscribe Openly to the XSLT for the feeds and to the Feeds page.

## 2025-05-05

### Added

- oembed data for Slack. Inspired by [Kevin Mark's Decaying Silos post](https://www.kevinmarks.com/partialsilos.html).
- Validations in my Readme for the CSS and Atom Feed.

### Modified

- Model rail page to use the new CSS scroll properties to be a carousel. Inspired by [Chrome's carousels with CSS](https://developer.chrome.com/blog/carousels-with-css)
- Robots.txt - Added more crawlers to the ban list

### Removed

- The old model rail JS component

## 2025-03-16

### Modified

- Updated CSS for a tags in dark mode and some of the blog tags
- Fixed the XML feed for FireFox

## 2025-03-09

### Added

- Notes.json
- Pages.json
- Way to search the site using OpenSearch

### Modified

- Fixed CSS for light-mode links and date for Blog

## 2025-03-06

### Modified

- Updated Snake game to be playable with a mouse

## 2025-03-02

### Added

- Notes feed
- Sitemap Stylesheet
- My own way of generating the sitemap.xml
- [Description of a project file](/doap.xml)

### Modified

- Update to Feed Stylesheet

### Removed

- notes.html
- sitemap.html
- Jekyll-Sitemap
- Feed.html from the head, on the grounds that I deleted it

## 2025-02-23

### Added

- Stylesheet for Feed.xml

### Modified

- Explicitly set the size of the main image
- Fix typo in projects
- Remove div from NavBar
- Made Open Graph URL an absolute URL
- Change link styling in light-mode for more contrast
- Added more data into the XML feed

### Removed

- Feed.html

## 2025-02-15

### Added

- Added web-p versions of pictures into the footer

### Modified

- Added Change log to Nav
- Fixed label issue with Dark mode picker
- Moved NavBar toggle
- Updated Robots.txt
- Fixed alt tag of Open Graph Image
- Fix issue with Notes feed
- Add absolute URL to logo in navbar

## 2025-02-11

### Added

- Light-dark mode switcher
- WebP versions of pictures
- New Web-Component of the Navbar

### Modified

- Updated Alt-Texts on Project images.
- Updated images on homepage to use the Picture tag so that they can use WebP images. And lazy loading.
- Removed the Modal popup on the homepage and switched to using the details tag.
- Hide the hint report from Jekyll so that it would not start checking itself.
- NavBar no longer requires JavaScript to work.
- Fixed MatterSphere link.
- Rounded main picture.
- Hidden the Tableau skill. Although I maintain that it is better than Power BI!
- Converted homepage from MarkDown to HTML (apart from the headings it was all in HTML anyway).
- Fixed H-feed to remove last line
- Fixed issue with PWA

### Removed

- LinkedIn Badge from About page
- CSS/SCSS for the homepage. Combined into the main SCSS.
- Bootstrap

## 2025-02-01

### Changed

- Minified remaining CSS
- Changed CSS to non-blocking
- Made JavaScript deferred where possible
- Fix PageSpeed Insights issues
- Fixed issue with label on contact form
- Fixed jumped header on home screen
- Added Notes to Sitemap HTML

### Removed

- Font Awesome

## 2025-01-29

## Changed

- Issues from WebHint
- Added WebMentions to Posts
- Added sitemap to footer
- Started converting CSS to SCSS, as this is set to minify

## 2025-01-21

### Changed

- Rogue Like Space, fixed ESLint issues
- Keyboard, fixed ESLint issues

## 2025-01-19

### Added

- StyleLint package

### Changed

- Various issues in the head
- Various StyleLint issues

## 2025-01-11

### Added

- feed.html, the H-feed of my blog

### Changed

- Updated my h-card entries so that I had a relative URL for the pictures
- Updated the Post layout to display the tags (also fixed the two word tags so that they showed as one tag)
- Updated the CSS to display the tags in various colours
- Fixed the month in the Humans.txt (that certainly isn't automated 😉)
- Moved the various Post's header images into the meta data, so that they are more consistently rendered
- Added the text content and image into the Feed.json file

## 2024-12-26

### Added

- Sitemap.html

### Changed

- URL structure of blog
- Fixed feeds.json to take tags rather than categories
- Added Open Graph Images

## 2024-12-08

### Added

- Changelog
- Feeds page

### Changed

- Added last modified at data to all pages
- Humans.txt, fixed it so that it gets the last date of the site. Also changed Twitter to Github
