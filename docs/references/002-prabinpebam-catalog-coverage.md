# Reference 002 — prabinpebam/liquid-glass-for-web

Status: selected as a **catalog coverage and showcase organization reference only**. All styling, optics, motion, component visuals and behavior from this source are explicitly rejected as design references. Do not copy its CSS, JavaScript, visual assets, material parameters, or component implementations.

- [Live catalog](https://prabinpebam.github.io/liquid-glass-for-web/)
- [Repository](https://github.com/prabinpebam/liquid-glass-for-web)
- [Inventory at inspected revision](https://github.com/prabinpebam/liquid-glass-for-web/blob/8b38bd717de1053b73125a6ffa854a02302f156a/docs/reference/design-library/component-inventory.md)
- [Gallery demo factories at inspected revision](https://github.com/prabinpebam/liquid-glass-for-web/blob/8b38bd717de1053b73125a6ffa854a02302f156a/docs/js/components.js)

## User feedback / selected qualities

- A large, comprehensive, browseable page that exposes every element individually for inspection.
- Use the source inventory as a starting checklist when agreeing our component scope, not as the final approved list.
- Keep isolated interactive examples for each component, so each can be reviewed and approved independently.
- The appearance, styling, glass rendering and interaction behavior of this source are not to be adopted. Reference 001 remains a separate optical reference.

## Source coverage inventory — 227 candidate entries

Names extracted from the upstream inventory; descriptions and implementation not copied. The source includes both built and planned entries, not all of them are live demos. Foundations and structural utilities are included for completeness; this does not mean they must be glass or appear as separate interactive components in our final scope. All entries remain candidates, not approvals.

### L0 — Foundations (tokens)

- [ ] Color
- [ ] Typography
- [ ] Spacing
- [ ] Sizing
- [ ] Radius
- [ ] Elevation
- [ ] Glass / material
- [ ] Motion
- [ ] Z‑index
- [ ] Semantic
- [ ] Breakpoints
- [ ] Opacity / state
- [ ] Border
- [ ] Aspect ratios

### L1 — Atoms (non‑interactive primitives)

**Structure & surface**

- [ ] Surface
- [ ] Box / Frame
- [ ] Divider / Separator
- [ ] Spacer
- [ ] Scrim / Overlay backdrop
- [ ] Portal root
- [ ] Aspect ratio box

**Typography & content**

- [ ] Text
- [ ] Heading
- [ ] Link / Anchor
- [ ] Code (inline)
- [ ] Kbd
- [ ] Blockquote
- [ ] List markers
- [ ] Truncate / Ellipsis
- [ ] Highlight / Mark

**Indicators & status**

- [ ] Icon
- [ ] Badge / Counter
- [ ] Dot / Status indicator
- [ ] Tag / Chip (display)
- [ ] Pill / Label
- [ ] Spinner
- [ ] Progress (linear)
- [ ] Progress (circular/ring)
- [ ] Skeleton
- [ ] Keycap / Shortcut hint

**Media**

- [ ] Image
- [ ] Avatar
- [ ] Thumbnail
- [ ] Video (bare)
- [ ] Icon‑graphic / Illustration slot

**Utility & accessibility**

- [ ] VisuallyHidden
- [ ] Focus ring
- [ ] Live region
- [ ] Skip link

### L1 — Elements (interactive single controls)

**Buttons & actions**

- [ ] Button
- [ ] Icon button
- [ ] FAB
- [ ] Toggle button
- [ ] Split button
- [ ] Link button
- [ ] Close button
- [ ] Copy button

**Text entry**

- [ ] Text input
- [ ] Textarea
- [ ] Password input
- [ ] Search input
- [ ] Number input / Stepper
- [ ] PIN / OTP input
- [ ] Tag / Token input
- [ ] Inline edit
- [ ] Masked input

**Selection & toggles**

- [ ] Checkbox
- [ ] Radio
- [ ] Switch / Toggle
- [ ] Slider
- [ ] Range slider
- [ ] Segmented control
- [ ] Select (native)
- [ ] Rating
- [ ] Color swatch / picker input
- [ ] File input

**Date & time (primitive)**

- [ ] Date input
- [ ] Time input
- [ ] Month/Week input

### L2 — Components (molecules)

**Forms**

- [ ] Form field
- [ ] Fieldset / Field group
- [ ] Input group / Addon
- [ ] Checkbox group
- [ ] Radio group
- [ ] Toggle group
- [ ] Combobox
- [ ] Autocomplete
- [ ] Multi‑select
- [ ] Form actions bar

**Navigation**

- [ ] Tabs
- [ ] Breadcrumb
- [ ] Pagination
- [ ] Menu
- [ ] Menu item / Submenu
- [ ] Dropdown menu
- [ ] Nav list / Sidebar item
- [ ] Stepper (navigation)
- [ ] Anchor nav / On‑this‑page
- [ ] Link list / Footer links

**Disclosure**

- [ ] Accordion
- [ ] Disclosure / Collapse
- [ ] Tree / Tree item
- [ ] Show‑more / Read‑more

**Overlays & contextual**

- [ ] Tooltip
- [ ] Popover
- [ ] Context menu
- [ ] Dropdown panel
- [ ] Hovercard

**Feedback & status**

- [ ] Alert / Inline message
- [ ] Banner
- [ ] Toast / Snackbar
- [ ] Callout / Note
- [ ] Empty state
- [ ] Error state
- [ ] Loading overlay
- [ ] Progress steps
- [ ] Result / Status screen

**Data display**

- [ ] Card
- [ ] List / List item
- [ ] Description list
- [ ] Stat / KPI / Metric
- [ ] Tag list / Chip group
- [ ] Avatar group
- [ ] Timeline
- [ ] Table (basic)
- [ ] Tooltip‑label / Definition
- [ ] Comparison row

**Media**

- [ ] Media object
- [ ] Figure / Caption
- [ ] Image grid tile
- [ ] Audio control bar
- [ ] Video control bar

**Search & buttons (composed)**

- [ ] Search bar
- [ ] Button group
- [ ] Filter chips
- [ ] Quantity selector

### L3 — Compound components (organisms)

**App chrome & navigation**

- [ ] Navbar / App bar
- [ ] Sidebar / Nav drawer
- [ ] Navigation rail
- [ ] Bottom navigation
- [ ] Toolbar
- [ ] Command palette
- [ ] Global search
- [ ] Breadcrumb bar
- [ ] Page header
- [ ] Footer

**Overlays & flows**

- [ ] Modal / Dialog
- [ ] Confirm dialog
- [ ] Drawer / Sheet
- [ ] Popover menu
- [ ] Notification center
- [ ] Toast region
- [ ] Onboarding tour
- [ ] Cookie consent

**Forms & data entry**

- [ ] Form (full)
- [ ] Wizard / Multi‑step form
- [ ] Login / Auth form
- [ ] Date picker
- [ ] Date range picker
- [ ] Time / Scheduler picker
- [ ] Color picker (full)
- [ ] File uploader / Dropzone
- [ ] Rich text editor
- [ ] Settings panel

**Data & tables**

- [ ] Data table
- [ ] Data grid
- [ ] Tree table
- [ ] List with toolbar
- [ ] Faceted filter panel
- [ ] Chart card
- [ ] Dashboard widget
- [ ] Calendar / Scheduler
- [ ] Kanban board
- [ ] Stats grid

**Communication & social**

- [ ] Chat / Message thread
- [ ] Comment thread
- [ ] Activity feed
- [ ] Mention/Tag composer
- [ ] Reaction bar
- [ ] User card / Profile card
- [ ] Mentions popover

**Media & content**

- [ ] Media player
- [ ] Image gallery / Lightbox
- [ ] Carousel
- [ ] Video hero
- [ ] Article / Prose body

**Commerce**

- [ ] Product card
- [ ] Product detail
- [ ] Pricing table
- [ ] Cart / Mini‑cart
- [ ] Checkout flow
- [ ] Order summary
- [ ] Review list

### L4 — Layouts (structural primitives & page scaffolds)

**Structural primitives (composable)**

- [ ] Stack (V/H)
- [ ] Inline / Cluster
- [ ] Grid
- [ ] Columns
- [ ] Center
- [ ] Cover
- [ ] Sidebar layout
- [ ] Switcher
- [ ] Reel
- [ ] Frame
- [ ] Container / Section
- [ ] Spacer / Gap

**Application shells**

- [ ] App shell
- [ ] Dashboard layout
- [ ] Master–detail / Split view
- [ ] Settings layout
- [ ] Three‑column (feed)
- [ ] Focused/task layout
- [ ] Full‑screen canvas

**Page templates**

- [ ] Auth page
- [ ] Landing / Marketing page
- [ ] Hero section
- [ ] Feature section
- [ ] Pricing page
- [ ] Content / Docs page
- [ ] Profile page
- [ ] Search results page
- [ ] Empty / Error / 404 / 500
- [ ] Print layout

**Responsive & overlay infrastructure**

- [ ] Breakpoint provider
- [ ] Overlay layer / Portal stack
- [ ] Sticky region
- [ ] Scroll area
- [ ] Resizable panes

## Gallery implementation coverage

The source exports 88 demo mount identifiers (including its material lab). These are separate from the broader planned inventory and do not establish that each demo works or is approved.

- materialLab
- toggle
- slider
- button
- iconButton
- fab
- closeButton
- skeleton
- avatar
- segmented
- checkbox
- radio
- search
- filterChips
- tag
- surface
- card
- toast
- alert
- input
- textarea
- otp
- formField
- tabs
- pagination
- menu
- sidebarNav
- navbar
- commandPalette
- toolbar
- accordion
- tooltip
- stat
- list
- table
- dataTable
- modal
- authForm
- datePicker
- mediaPlayer
- chatThread
- productCard
- pricingTable
- toggleButton
- splitButton
- numberStepper
- password
- tagInput
- select
- fileInput
- rating
- buttonGroup
- quantity
- combobox
- autocomplete
- radioGroup
- inputGroup
- breadcrumb
- dropdownMenu
- stepper
- popover
- tree
- banner
- emptyState
- loadingOverlay
- timeline
- mediaObject
- pageHeader
- footer
- drawer
- notificationCenter
- onboardingTour
- formFull
- wizard
- fileUploader
- richTextEditor
- settingsPanel
- dataGrid
- chartCard
- scheduler
- kanban
- facetedFilter
- commentThread
- imageGallery
- carousel
- profileCard
- cart
- checkout

## Our review boundary

During discovery merge this candidate inventory with our own work and further references, de-duplicate aliases and overlapping components, and agree each inclusion and variants. Preserve the previously requested approved/unapproved views and clickable screen prototypes. The exact catalog organization is to be agreed; the upstream tier structure is not an architectural decision for us.

Source inspection only; no live-browser interaction test or upstream code import performed.
