# Design vocabulary

Describing exactly what you want from AI isn't always easy. So people end up typing things like "make it more modern" or "make it pop", leaving the AI to figure out what they actually mean. Very often, there's already a word for what you have in mind. Once you know it, you can ask for it in one sentence.

Here's the same request, written two ways:

- **Vague:** Make the features section look more modern.
- **Specific:** Turn the features section into a bento grid with one large card and three smaller ones. Use hairline borders instead of shadows, and stagger the cards as they appear.

Use the exact word in the audit rationale, the spec, and any prompt. If you don't know the word for something, take a screenshot and ask "What is this pattern called?" Then use that word in your next prompt.

## Layout

Words for how things are arranged on a page.

### Bento grid
A grid made up of cards in different sizes, usually with one or two larger cards standing out. Great for showing several features at once without making everything look the same.
**Prompt:** Show the features as a bento grid, with one large card for the main feature and three smaller ones around it.

### Masonry
Columns of equal width where each card keeps its own height, like Pinterest. Works particularly well for photo galleries and content with different lengths.
**Prompt:** Lay out the gallery as a masonry grid with 3 columns and 16px gaps. Don't crop the images.

### Full-bleed
An element that stretches all the way to the edges of the screen, without any side margins. Often used for large images, backgrounds and video.
**Prompt:** Make the hero image full-bleed, but keep the text aligned with the rest of the page.

### Container
An invisible box that keeps your content from stretching too wide on larger screens. It usually has a maximum width and stays centered on the page.
**Prompt:** Put the page content in a centered container with a max width of 1200px, and 16px side padding on mobile.

### Split layout
A section divided into two halves, usually text on one side and an image on the other. Common for heroes and sign-up pages.
**Prompt:** Use a split layout for the sign-up page, with the form on the left and a full-height image on the right.

### Zigzag layout
Rows of text and image that swap sides each time. Image right, image left, image right. It's a nice way to walk through a few features without repeating the same row.
**Prompt:** Show these three features in a zigzag layout. On mobile, always put the image above the text.

### Sticky header
A header that stays at the top while the page scrolls underneath it. Other things can be sticky too, like a sidebar, a table header or a buy button.
**Prompt:** Make the header sticky. Once the page scrolls, give it a solid background and a thin line at the bottom.

### Floating nav
A navigation bar that sits slightly away from the edges of the screen, usually as a rounded pill. Instead of stretching across the entire page, it feels like it's floating above it.
**Prompt:** Replace the header with a floating nav: a centered pill, 16px from the top, that stays visible while scrolling.

## Components

The smaller building blocks you'll find on almost every interface.

### Breadcrumbs
The small trail of links that shows where you are, like Home / Projects / Settings. Useful when a product has pages inside pages.
**Prompt:** Add breadcrumbs above the page title. Every level should be a link except the current page.

### Stepper
A visual indicator showing how far along someone is in a multi-step process, like checkout or onboarding. On iOS, a stepper usually means a plus/minus control, so "progress stepper" is a safer term to use.
**Prompt:** Split this form into three parts with a progress stepper at the top: Details, Shipping, Payment.

### Tabs
A row of labels that switch between different sections in the same place.
**Prompt:** Split the settings page into tabs: General, Team and Billing. Underline the active one.

### Segmented control
It looks a bit like tabs, but it switches how you see the same content, like Day, Week and Month on a chart. The options sit together inside one rounded box, so keep them few and short.
**Prompt:** Add a segmented control above the chart to switch between Day, Week and Month.

### Command palette
A search box that opens on top of everything, usually with Cmd + K or Ctrl + K. You can use it to jump between pages, find things or trigger quick actions.
**Prompt:** Add a command palette that opens with Cmd + K. Include pages, recent items and quick actions.

### Combobox
A dropdown you can type into. The list gets shorter as you type, which makes it much better than a normal dropdown for long lists.
**Prompt:** Make the country field a combobox, so people can type to filter the list and pick with the arrow keys.

### Chip
A small rounded element you can tap, usually to filter something or to remove something you've selected.
**Prompt:** Add a row of filter chips above the list. Fill the selected ones and add a small x to remove them.

### Badge
A small label that shows a status or a number, like New or 3. It looks similar to a chip, but it's just there to display information, not to be clicked.
**Prompt:** Add a status badge to each invoice: Paid, Pending or Overdue.

### Kebab menu
The three vertical dots you see next to a list item or card. Clicking them usually reveals extra actions like Edit, Duplicate or Delete. When the dots are horizontal, it's called a meatball menu. Yes, really.
**Prompt:** Move Edit, Duplicate and Delete into a kebab menu at the end of each row.

### Split button
A button with two parts. Clicking the main part triggers the primary action, while the small arrow next to it opens a menu with related actions.
**Prompt:** Make Publish a split button, with Schedule and Save as draft in the dropdown.

## Overlays

Things that appear on top of the page. If you call all of them "popups", you'll probably get a random one.

### Drawer
A panel that slides in from the side of the screen. It's useful for showing more details about something without taking people away from the page they're currently on.
**Prompt:** When I click a row, open its details in a drawer from the right, 480px wide. Keep the table visible behind it.

### Bottom sheet
Pretty much the same idea as a drawer, but for mobile. It slides up from the bottom of the screen and can usually be dismissed by swiping it down.
**Prompt:** On mobile, open the filters in a bottom sheet with a drag handle. Let people swipe down to close it.

### Popover
A small panel that appears next to the element you clicked. It can contain buttons, inputs or a short form.
**Prompt:** Open the filters in a popover under the button. Close it when I click outside.

### Tooltip
A small label that appears when you hover over something. Usually just a few words explaining what an icon or button does. Don't put anything important in a tooltip, though, since phones don't have hover.
**Prompt:** Add tooltips to the icon buttons in the toolbar. Show them on hover and on keyboard focus.

### Toast
A short message that pops up near the edge of the screen and disappears by itself. Good for confirming that something worked.
**Prompt:** After saving, show a toast at the bottom right that says "Changes saved" with an Undo button.

### Banner
A full-width bar for something people need to know, like a failed payment or a trial that's about to end. Unlike a toast, it stays there.
**Prompt:** Show a banner at the top when the trial has 3 days left, with an Upgrade link and a close button.

## Surfaces

Words for how things look up close. These are usually what people mean by "make it look premium".

### Scrim
A dark, see-through layer between an image and the text on top of it, so the text stays readable. It's usually a gradient that fades out. The dimmed background behind a modal is called a scrim too.
**Prompt:** Add a scrim to the bottom half of the hero image, from 60% black to transparent, so the white text is easy to read.

### Backdrop blur
Blurs whatever is behind an element, creating that frosted-glass look. It's one of the main ingredients of glassmorphism.
**Prompt:** Give the nav a backdrop blur with a white background at 70% opacity.

### Mesh gradient
A gradient made up of several colors that blend into each other in soft, uneven shapes. Unlike a regular gradient, it doesn't follow one straight direction.
**Prompt:** Use a mesh gradient as the hero background in light blue, white and a little peach. Keep it subtle.

### Grain
A fine layer of noise on top of a color, gradient or photo. It adds some texture and helps hide the stripes you sometimes see in smooth gradients.
**Prompt:** Add a subtle grain over the gradient, around 5% opacity.

### Hairline
A very thin line, usually 1px and barely darker than the background. It separates things quietly.
**Prompt:** Remove the shadows from the cards and use 1px hairline borders instead, in black at 8% opacity.

### Elevation
How high something seems to sit above the page. The higher it is, the bigger and softer its shadow.
**Prompt:** Use three levels of elevation: no shadow for cards, a small one for dropdowns and a large one for modals.

### Dot grid
Small, evenly spaced dots, like a dotted notebook. A simple way to give an empty background some texture.
**Prompt:** Add a dot grid behind the hero, with 1px dots, 24px apart, in a very light grey.

### Edge fade
A gradient or mask that gradually fades content out at the edges instead of cutting it off. Often used for scrolling logo rows and horizontal carousels.
**Prompt:** Add an edge fade to both sides of the logo row, so the logos fade out instead of getting cut off.

## Text

A few words for the text around your headline, and for what happens when there's too much of it.

### Eyebrow
A small line of text above a headline, usually a category or short label. AI tools love adding these to almost every section, so it's just as useful when you want to get rid of them.
**Prompt:** Remove the eyebrows above the section titles. Keep only the one in the hero.

### Subhead
The sentence or two under a headline that explains it.
**Prompt:** Write a subhead for the hero. One sentence, under 20 words, saying what the product does and who it's for.

### Line clamp
Cuts text off after a set number of lines and ends it with "…". It keeps cards the same height, no matter how long the titles are.
**Prompt:** Clamp the card titles to 2 lines and the descriptions to 3.

### Balanced text
Adjusts how text wraps so the lines of a headline are roughly the same length. It helps avoid situations where one word gets left alone on the last line. In CSS, this is called `text-wrap: balance`.
**Prompt:** Use balanced text wrapping on all headlines.

## States

What people see while something is loading, empty or wrong. AI often skips these unless you ask for them by name.

### Skeleton
Grey placeholder shapes that match the layout of the content while it's loading. They make the wait feel less abrupt and prevent the page from jumping around when the real content appears.
**Prompt:** Replace the loading spinner with a skeleton that matches the layout of the list.

### Empty state
What people see when there's nothing to show yet, like a new account with no invoices. A good one says what will go here and gives people a way to start.
**Prompt:** Design an empty state for the invoices page, with a short title, one sentence and a Create invoice button.

### Focus ring
The outline that shows which element is selected when someone moves around with the keyboard. It's easy to forget, and some people can't use your product without it.
**Prompt:** Add a visible focus ring to every button, link and input: 2px, in the brand color, with a 2px gap.

### Inline validation
Checking a form while people fill it in and showing the message right next to the field, instead of a list of errors at the end.
**Prompt:** Add inline validation to the form. Check each field when I leave it and show the error right below it.

### Progressive disclosure
Showing people only what they need right now and keeping the rest hidden until they need it. Particularly useful when a screen or form starts feeling overwhelming.
**Prompt:** Use progressive disclosure on this form. Show the required fields and hide the rest under "Advanced options".

### Optimistic UI
When the interface updates immediately after an action, without waiting for the server to confirm it. For example, you tap Like and the heart fills right away. If something goes wrong, it switches back.
**Prompt:** Make the like button optimistic. Update the heart and the count right away, and undo it if the request fails.

## Motion

Motion is probably one of the hardest things to describe without knowing the right words. "Make it smooth" can mean almost anything.

### Ease-out
Movement that starts fast and slows down at the end. It feels quick and natural, so it's a good default for anything that appears on screen.
**Prompt:** Open the dropdown in 200ms with an ease-out. No bounce.

### Spring
An animation that behaves like a real spring. It can slightly overshoot its target before settling into place. Works nicely for draggable elements, toggles and interactive components.
**Prompt:** Use a spring animation for the toggle, with very little bounce.
Resource: For more references, check out https://www.easing.dev/ (not sponsored or anything :))

### Scroll reveal
Elements that appear as you scroll down to them, usually with a small fade and a move up.
**Prompt:** Add a scroll reveal to each section. Fade in and move up 16px, only once. Turn it off for people who prefer reduced motion.

### Stagger
A group of items that appear one after another instead of all at once, with a tiny delay between them.
**Prompt:** Stagger the cards when they appear, with 50ms between each one.

### Marquee
A row of content that continuously moves sideways in a loop. You've probably seen this on landing pages with customer logos or testimonials.
**Prompt:** Turn the logo row into a slow marquee with an edge fade on both sides. Pause it on hover.

### Parallax
When different layers move at different speeds as you scroll, creating a sense of depth. It's easy to overdo, so a little usually goes a long way.
**Prompt:** Add a subtle parallax to the hero, with the background moving slower than the text.

### Crossfade
When one element fades out while another fades in, in the same place.
**Prompt:** When I switch tabs, crossfade the content in 150ms instead of sliding it.

### Shared element transition
An animation where an element moves between screens while keeping its identity. For example, a thumbnail in a project grid grows into the full header image when you open that project.
**Prompt:** When I open a project, use a shared element transition so the thumbnail grows into the header image.

## Putting them together

These words get much more useful once you combine a few of them. A simple order to follow is layout, components, appearance, states, and motion.

For example, here's a full prompt for a pricing page:

**Prompt:** Build a pricing page in a centered container, 1200px max. Add a segmented control to switch between monthly and yearly. Use three cards with hairline borders and a badge on the recommended one. No eyebrows. Show a skeleton while the prices load, and crossfade them when the period changes.

## Cheatsheet

- **Layout:** bento grid, masonry, full-bleed, container, split layout, zigzag layout, sticky header, floating nav
- **Components:** breadcrumbs, stepper, tabs, segmented control, command palette, combobox, chip, badge, kebab menu, split button
- **Overlays:** drawer, bottom sheet, popover, tooltip, toast, banner
- **Surfaces:** scrim, backdrop blur, mesh gradient, grain, hairline, elevation, dot grid, edge fade
- **Text:** eyebrow, subhead, line clamp, balanced text
- **States:** skeleton, empty state, focus ring, inline validation, progressive disclosure, optimistic UI
- **Motion:** ease-out, spring, scroll reveal, stagger, marquee, parallax, crossfade, shared element transition
