# PRD: App icon and web logo

**Design:** [To-do app design: web and iOS](https://claude.ai/artifact/7iUZCWuKoQ67wizassdQYc). See the screens "Web: logo", "iPhone: app icon" and "Web: logo and tab icon". The link opens only for people the design is shared with, so the requirements below also describe it in words.

## Problem
The iPhone app has no icon, so it shows a blank placeholder on the home screen. The web app has no logo and no icon in the browser tab. Both are hard to spot, and nothing shows that they are the same product.

## Goal
A person recognises the to-do app at a glance on the iPhone home screen, in a browser tab and at the top of the web page, because all three show the same mark.

## Users
- One person managing their own tasks. No accounts, no sharing in this version.

## Requirements

### The mark (both apps)
1. **One mark:** a white tick with rounded ends, centred on a solid blue square. The blue is the app's accent colour, `#2F5BEA`. No text, gradient or shadow.
2. **Source:** every size is made from this SVG, so the shape is the same everywhere:
   ```svg
   <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1024 1024">
     <rect width="1024" height="1024" rx="230" fill="#2F5BEA"/>
     <path d="M268 536L440 708L764 336" fill="none" stroke="#FFFFFF" stroke-width="112" stroke-linecap="round" stroke-linejoin="round"/>
   </svg>
   ```

### iOS app (`relay-pilot-ios`)
3. **App icon:** the mark is the app's icon on the home screen and everywhere else iOS shows it, such as Search and Settings.
4. The icon image is a 1024x1024 PNG with no transparency and square corners (the SVG without `rx`), because iOS rounds the corners itself.
5. The screens inside the app do not change.

### Web app (`relay-pilot`)
6. **Logo:** the mark, with its rounded corners, shows at 40x40 px to the left of the "To-do" title, 12 px from it and centred on it vertically. The size is the same on desktop and phone width.
7. The title keeps its text, font and size, and nothing below it moves.
8. The logo is decoration: screen readers still read the title as "To-do" only. It is not a link or a button.
9. **Browser tab icon:** the tab shows the mark next to the page title "To-do". Browsers that can't show an SVG icon get a 32x32 PNG with the same mark.
10. The logo and the tab icon are files in the web app itself. Nothing is loaded from another site.

## Acceptance examples
- Install the iPhone app and go to the home screen: the blue icon with the white tick shows, not a blank placeholder.
- Open the web app at 1280x800: the logo is left of "To-do", and the add card is where it was before.
- Open it at 375x667: the logo and "To-do" are on one line, and the page does not scroll sideways.
- Look at the browser tab: the mark shows next to "To-do".
- With a screen reader, the page heading is read as "To-do".

## Out of scope
- A logo inside the iPhone app, and a launch screen.
- Changing the app's name. The text under the iPhone icon stays "TodoApp".
- Custom dark or tinted versions of the iPhone icon. iOS makes its own.
- Installing the web app on a home screen (web manifest, Apple touch icon).
- A logo with lettering, and images for social media or the App Store page.
- Any backend change.

## Delivery notes (for the dev and QA agents)
- The code goes in `relay-pilot` and `relay-pilot-ios` only. The two have no merge order.
- **Title test:** AC147 in `e2e/look.spec.ts` checks that the title is 720 px wide and starts at the left edge of the content. Placing the logo inside the `h1` keeps that true, so no existing test needs to change.
- **Tab icon test:** the dev server answers `200` with the HTML page for a file that doesn't exist. Check that each icon file comes back as an image, not only its status.
- **Tests name their AC**, as before. AC numbers continue after the last one used by any earlier issue, #21 included.
- **Web proof:** the Vitest and Playwright suites pass, on Chromium, Firefox and WebKit at 1280x800 and 375x667.
- **iOS proof:** a unit test checks that the built app names its icon, and QA adds a simulator screenshot of the home screen.

## Success measure
- The QA report for this delivery shows every AC passing, with Playwright screenshots of the web header and a simulator screenshot of the home screen, and the QA owner approves it.
