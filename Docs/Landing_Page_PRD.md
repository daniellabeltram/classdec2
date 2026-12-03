# Product Requirements Document: Personal Brand Photography Landing Page

## Executive Overview
**Product:** Daniella Beltram Photography: Personal Brand Photoshoot ("The Signature Brand Session," $750)
**Business:** Daniella Beltram Photography, West Palm Beach, FL (serving Palm Beach County: West Palm Beach, Boca Raton, Jupiter)
**Purpose:** Convert problem-aware women who run small service businesses (estheticians, salon and lash studio owners, wellness pros, local creatives) by naming the pain of looking "amateur" online, building trust through visual proof and client results, and showing that a professional brand shoot is an investment that pays for itself in new bookings.

**Primary Avatar:** Megan Torres, 34, licensed esthetician and owner of a one-room skincare studio in Boca Raton. She's excellent at her craft but embarrassed by her blurry, yellow-lit photos and five-year-old profile picture. She envies polished competitors and is overwhelmed by doing everything herself. She says "I'm not photogenic" and "marketing feels like gambling." She trusts peer recommendations, needs set pricing, and must believe 2–3 new clients will cover the cost.

**Primary Conversion:** "Book Your Session" (routes to the booking/intake flow, with a deposit to reserve a date)
**Secondary Conversion:** "See If It Pays for Itself" (ROI calculator) and "Get the Free Brand Photo Prep Guide" (email capture)

> **Placeholder rule:** Anything in `[BRACKETS]`, including testimonials, client names, statistics and counts, must be replaced with real, verified content before launch. Never publish invented reviews or results.

---

## Page Architecture & UI Components

### 1. Navigation Bar
**Requirements:**
- **Position:** Fixed/sticky header, visible on scroll
- **Components:**
  - Logo / wordmark "Daniella Beltram" (left-aligned, links to home)
  - Primary navigation links: Portfolio, How It Works, Packages, Results, FAQ
  - Secondary actions: "Book Your Session" (primary CTA, Shimmer Button), "Client Login" (text link to gallery delivery, optional)
- **Behavior:**
  - Desktop: Horizontal navigation
  - Mobile: Hamburger menu with a slide-out drawer from the right with a backdrop blur, and "Book Your Session" pinned at the bottom of the drawer
  - Transparent over the hero, then frosted-glass background (`bg-white/80 backdrop-blur`) after 80px of scroll, and the header shrinks
- **Specifications:**
  - Height: 72px desktop (shrinks to 64px on scroll), 60px mobile
  - Max-width: 1440px, centered
  - Z-index: 1000

---

### 2. Hero Section
**Requirements:**
- **Layout:** Two-column split (55/45): copy left, image collage right
- **Copy Structure:**
  - **Pre-headline badge:** Pill-shaped badge with a camera icon
    - Copy: "Personal Brand Photography for Palm Beach Business Owners"
    - Alt (once verified): "Trusted by [X]+ Local Women-Owned Businesses"
  - **Headline (H1, DM Serif Display):** 60–80 characters, outcome-focused, in the avatar's language
    - Primary: "Finally Look as Good Online as Your Work Is in Person"
    - A/B variant: "Stop Losing Clients to a Feed That Doesn't Show What You Do"
  - **Subheadline:** 150–200 characters
    - "A guided 2-hour brand session in your own studio, plus 40 polished photos that build trust, refresh your feed and website, and help fill your calendar. No posing experience needed."
  - **Trust Indicators:** Row of 5–7 small client business logos or names, grayscale with color on hover `[REAL CLIENT LOGOS WITH PERMISSION]`
  - **Dual CTA Strategy:**
    - Primary: "Book Your Session" (Shimmer Button, Rose Clay `#C06C5E`)
    - Secondary: "See Real Transformations" (outline button, scrolls to the Before/After section)
    - Micro-copy under CTAs: "Set pricing • Payment plans available • Photos delivered in 2 weeks"

**Visual Component:**
- **Type:** Editorial image collage (3 images in an overlapping bento layout) showing a client at work in her studio, a confident portrait, and a detail shot (hands, products)
- **Requirements:**
  - Golden-hour, warm lighting consistent with the brand
  - Subtle motion: images Blur-Fade in staggered, slow 1.02 parallax on scroll
  - Floating overlay "result chips" (glass cards), e.g. "40 edited images," "Delivered in 14 days," "[X] new inquiries in the first week `[VERIFIED CLIENT RESULT]`"
  - Image dimensions: 800×1000px minimum per image, WebP/AVIF, retina (2x)

**Technical Specifications:**
- Section height: 90vh minimum
- Background: Light Golden Hour wash (Linen Cream `#F7E7D3` → White) with the full gradient used only as a soft blurred blob behind the collage
- Responsive breakpoint at 1024px: stack to a single column with the image collage below the CTAs
- CTA buttons: minimum 48px touch target

---

### 3. Problem/Pain Point Section
**Requirements:**
- **Purpose:** Reflect the avatar's daily frustrations back to her so she feels seen. Focus on embarrassment, envy and overwhelm.
- **Structure:** Question headline + 3 pain cards + empathy line

**Content Components:**
- **Section Headline (H2):** "Is Your Instagram Quietly Costing You Clients?"
- **Problem Statements (3-column grid):**
  - **Column 1: "The 'Garage Sale' Feed"** Phone photos under yellow studio lights make your space, and your results, look dull and cheap. You know your work is better than it looks.
  - **Column 2: "Nothing of You Worth Posting"** Forty selfies for one usable shot. A profile photo from a five-year-old wedding. Clients can't connect with an expert they can't see.
  - **Column 3: "Hours Lost in Canva"** You've tried ring lights, templates and filters. It still doesn't look professional, and it's eating the time you should be spending with clients.
- **Supporting Statistics:** Each card includes one large stat with a source citation
  - Format: Large number (48px bold, Rose Clay) + one line + source
  - `[INSERT VERIFIED STAT + SOURCE]`. Research a credible figure for each card (e.g. consumer trust in businesses with professional imagery, the share of people who check a business's social media before booking, or time small-business owners spend on content). Do not publish without a real source.
- **Empathy Line (centered, italic serif):** "You're amazing at what you do. Your photos just haven't caught up yet."
- **Visual Treatment:** Heroicons outline line icons (camera, user-circle, clock) at a 2px stroke with Terracotta `#D98A6B` accents

**Technical Specifications:**
- Background: Light Gray `#F5F3F0` (contrasts with the hero)
- Padding: 120px top/bottom desktop, 80px mobile
- Grid: CSS Grid, 3 columns desktop, 1 column mobile
- Typography: H2 (36–40px DM Serif Display), body (18px Inter), stats (48px bold)

---

### 4. Solution Positioning Section
**Requirements:**
- **Purpose:** Position the brand session as the answer, and reframe photos as a growth tool rather than a vanity expense
- **Structure:** Narrative + Before/After proof

**Content Components:**
- **Headline (H2):** "Brand Photos That Show People Exactly Why They Should Book You"
- **Solution Narrative:**
  - **Paragraph 1 (bridge):** You don't need more posts. You need the *right* images. When your photos match the quality of your work, people stop scrolling past and start booking.
  - **Paragraph 2 (methodology):** Daniella photographs you in your own space, doing what you do best. Guided direction (no awkward posing) and golden-hour light let your real expertise and personality come through.
  - **Paragraph 3 (outcome):** You walk away with a year's worth of on-brand images for your Instagram, website, launches and collabs, and the confidence to finally show up as the expert you are.
- **Visual Proof: Before/After Brand Transformation Slider (custom component)**
  - Left: the client's old DIY photo or feed screenshot. Right: their new brand image or refreshed grid.
  - Drag handle with the label "Drag to see the difference"
  - `[REAL CLIENT BEFORE/AFTER WITH WRITTEN PERMISSION]`
- **Unique Value Proposition Callout:** Highlighted card with a Border Beam
  - "Unlike stock photos or a friend with a phone, every image is of *you*, in *your* space, planned around *your* brand and what you need to post next."

**Technical Specifications:**
- Layout: Centered content, max-width 1200px
- Slider: 60% width desktop, full width mobile, swipe-enabled
- Micro-interactions: Elements Blur-Fade in on scroll
- Background: White, minimal

---

### 5. Features & Benefits Section ("What's Included")
**Requirements:**
- **Purpose:** Tie each part of the session to a business outcome
- **Structure:** Alternating image-text layout, 5 feature blocks

**Content Framework (per block: icon, H3 name, 3–4 sentence benefit description, metric callout, supporting photo):**

```
Feature 1: Pre-Shoot Brand Strategy Call
Visual: Moodboard / shot-list mockup
Description: "Before we ever pick up a camera, we plan your shot list around what you actually need to post: services, launches, your website, your story. No wasted frames, no guessing. You'll know exactly what we're creating and why."
Metric Callout: "30-minute planning call"

Feature 2: Guided, No-Posing-Required Session
Visual: Behind-the-scenes photo of a client mid-treatment
Description: "Not a camera person? Perfect. Daniella directs you through natural moments doing what you love, so you forget the camera's there. Clients say it feels more like a conversation than a photoshoot."
Metric Callout: "2 hours • 2 locations"

Feature 3: 40 Professionally Edited Images
Visual: Grid of finished images
Description: "Warm, editorial edits that match your brand colors and feel like you, not a filter. Enough variety (portraits, action, details, your space) to refresh your feed, website and marketing for months."
Metric Callout: "40 images, delivered in 14 days"

Feature 4: Content-Ready Formats
Visual: Phone mockup with an IG post + story + website hero
Description: "Every image is delivered in full resolution plus web and Instagram-ready crops (4:5, 9:16, 16:9), so you can post the same day your gallery arrives. No resizing, no Canva battles."
Metric Callout: "3 crops per image"

Feature 5: Session Prep Hub & Confidence Guide
Visual: Checklist UI screenshot
Description: "From what to wear to how to prep your studio, you'll get a personalized checklist after booking. You'll show up calm, ready and excited, not dreading it."
Metric Callout: "Personalized prep checklist"
```

**Layout Pattern:** Alternating. Block 1 image right, Block 2 image left, and so on.

**Technical Specifications:**
- Each block: full-width container, max-width 1200px content
- Spacing: 100px between blocks
- Images: 600×450px (4:3), consistent ratio, rounded `xl` (1rem)
- Responsive: stack to a single column at 768px (image on top)
- Scroll animation: fade + 20px slide up

---

### 6. ROI Calculator Section ("Will It Pay for Itself?")
**Requirements:**
- **Purpose:** Overcome the "marketing feels like gambling" objection with a personalized payback number
- **Type:** Interactive calculator (React)

**Functional Components:**
- **Input Fields:**
  - Average service price ($, number input, default 120)
  - Average visits per client per year (slider, 1–24, default 6)
  - New clients you'd like per month from better photos (slider, 1–10, default 2)
  - Session package (select: Mini $450 / Signature $750 / Content Day $1,500, default Signature)
- **Calculation Logic:**
  - Clients needed to cover the session: `ceil(packagePrice / servicePrice)`
  - Annual value per new client: `servicePrice × visitsPerYear`
  - Projected 12-month revenue from new clients: `newClientsPerMonth × 12 × servicePrice × visitsPerYear × 0.5` (the 0.5 factor assumes clients join evenly across the year, so they average half a year of visits)
  - Return multiple: `projectedRevenue / packagePrice`
- **Output Display:**
  - Hero number (56px, Rose Clay): "Just **[N] new clients** cover your session"
  - Secondary: "Projected first-year value: **$[X]** (about [Y]× your investment)"
  - Bar comparison: session cost vs. projected first-year value
  - Disclaimer (12px): "Estimates only, based on your inputs. Results vary."
  - CTA: "Book Your Session" + secondary "Email Me My Results" (captures name + email)

**Visual Design:**
- Centered, max-width 900px; card with soft shadow and 1px border
- Results in brand accent colors; Number Ticker animation on change

**Technical Specifications:**
- React component with `useState`, real-time updates
- Input validation: price $1–$2,000, positive integers only, sensible defaults
- Mobile: inputs stacked, results card sticky below inputs
- Optional email capture integrates with the email platform (see Forms)

**Formula:**
```javascript
const calculateROI = ({ servicePrice, visitsPerYear, newClientsPerMonth, packagePrice }) => {
  const clientsToCover = Math.ceil(packagePrice / servicePrice);
  const annualValuePerClient = servicePrice * visitsPerYear;
  // Clients are acquired evenly across the year, so on average each is active ~half the year
  const projectedFirstYearValue = newClientsPerMonth * 12 * annualValuePerClient * 0.5;
  const returnMultiple = projectedFirstYearValue / packagePrice;
  return { clientsToCover, annualValuePerClient, projectedFirstYearValue, returnMultiple };
};
```

---

### 7. Social Proof / Client Results Section
**Requirements:**
- **Purpose:** Build trust through peers. The avatar trusts other women business owners over ads.
- **Structure:** Featured client story + testimonial marquee + stats bar

**Featured Client Story:**
- Full-width feature: client portrait, business name/logo, business type and city
- 3 key results in large text, e.g. `[X] new inquiries in [Y] days | Raised prices [Z]% | Rebuilt website + IG grid` `[VERIFIED RESULTS ONLY]`
- Client quote (2–3 sentences) with name, title, business `[REAL QUOTE WITH PERMISSION]`
- Before/after feed grid image
- CTA: "Read [Client]'s Story" (link to blog/case page)

**Supporting Testimonials:**
- MagicUI Marquee of 6+ testimonial cards (pauses on hover; static 3-column grid when reduced motion is on)
- Per card: 1–2 sentence quote, name, business, small headshot, 5-star rating or result highlight
- `[REAL TESTIMONIALS ONLY]`. Pull from Google reviews and DMs with permission.

**Stats Bar:**
- 4 metrics with Number Ticker, e.g. "[X]+ Businesses Photographed | [6]+ Years Behind the Camera | [X] Five-Star Reviews | 14-Day Delivery"
- Use only real, verifiable numbers

**Technical Specifications:**
- Background: Linen Cream `#F7E7D3` band
- Content max-width: 1200px
- Equal-height cards via CSS Grid
- Responsive: 2 columns tablet, 1 column mobile (marquee becomes a swipeable carousel)

---

### 8. Pricing Section ("Packages")
**Requirements:**
- **Purpose:** Transparent, set pricing with no custom quote required (a key decision trigger)
- **Structure:** 3 package cards + comparison table + pricing FAQ

**Packages:**
- **Mini Refresh: $450** *(for a quick headshot and profile update)*
  - 1-hour session, 1 location
  - 20 edited images
  - Web + Instagram crops
  - Session prep guide
  - 14-day delivery
  - CTA: "Book Mini Refresh"
- **Signature Brand Session: $750** *(Most Popular, highlighted)*
  - "Most Popular" badge + Border Beam + elevated card
  - Everything in Mini, plus:
  - 2-hour session, 2 locations (your studio + one local spot)
  - 40 edited images
  - Pre-shoot brand strategy call
  - Personalized shot list
  - Outfit/look changes (up to 3)
  - Priority 10-day delivery
  - CTA: "Book Your Session" (primary button)
- **Content Day: from $1,500** *(for launches, rebrands and teams)*
  - Everything in Signature, plus:
  - Half-day session (4 hours)
  - 100+ edited images
  - Short behind-the-scenes video clips for Reels/TikTok
  - Product and team photos
  - CTA: "Plan My Content Day" (opens an inquiry form)

> Confirm final package contents and prices before launch.

**Payment Toggle (replaces Monthly/Annual):**
- "Pay in Full" / "3 Payments." Toggling animates prices (e.g. $750 → 3 × $250). Note: "$150 deposit reserves your date."

**Feature Comparison Table:**
- Below the cards; expandable ("Compare packages")
- Rows grouped by: Session, Images & Delivery, Planning & Support, Extras
- Checkmark/× for availability; collapsible groups

**Pricing FAQ (3–4 questions):**
- "What if I'm not photogenic?"
- "Can I split the payment?"
- "What if it rains or I need to reschedule?"
- "Do you travel outside Palm Beach County?"

**Trust Indicators:** "Set pricing, no surprise fees" • "Payment plans available" • "Free reschedule up to 72 hours before" `[CONFIRM POLICY]`

**Technical Specifications:**
- Max-width 1400px; cards equal height, minimum 520px
- Toggle: DaisyUI toggle with Framer Motion number transition
- Desktop: 3 columns; tablet: 3 columns with reduced padding; mobile: stacked with Signature first
- Hover: slight elevation; Signature card raised 8px with a 2px Rose Clay border

---

### 9. How It Works & Booking Confidence Section
*(Replaces the B2B "Integration & Security" section)*
**Requirements:**
- **Purpose:** Remove uncertainty about the process and payment safety
- **Structure:** Two sub-sections side by side

**How It Works (left):**
- **Headline:** "Easy From Booking to Gallery"
- 4-step vertical timeline with icons:
  1. **Book & Reserve:** Pick your package and date, pay a deposit.
  2. **Plan Together:** Strategy call + personalized prep checklist.
  3. **Shoot Day:** Two relaxed, guided hours. Just show up as you.
  4. **Gallery Delivered:** 40 edited images in an online gallery, ready to post.

**Booking Confidence (right):**
- **Headline:** "Booking Is Simple and Secure"
- Badges: secure checkout via `[Stripe / payment processor]`, calendar sync, instant email confirmation
- Bullets:
  - "Secure, encrypted online payments"
  - "Instant confirmation + calendar invite"
  - "Private online gallery delivery"
  - "Commercial-use license for your business marketing" `[CONFIRM LICENSE TERMS]`
- Link: "Read Booking Policies"

**Technical Specifications:**
- Background: Light Gray `#F5F3F0`
- Layout: 50/50 desktop, stacked mobile
- Badges: max height 48px, SVG
- Padding: 100px top/bottom

---

### 10. Behind-the-Scenes Video Section
**Requirements:**
- **Purpose:** Show what a session feels like, for visitors nervous about being on camera
- **Components:**
  - **Headline:** "See What Your Session Actually Feels Like"
  - **Video:** 60–120 second behind-the-scenes reel of a real session (setup, directing, laughing, the reveal on the back of the camera)
  - **Thumbnail:** Warm candid frame with a play button overlay
  - **Context text:** "No stiff poses. No awkward silence. Just you, doing what you love, while Daniella captures it."
  - **Secondary CTA below:** "Ready for yours? Book Your Session"

**Technical Specifications:**
- 16:9 container, max-width 900px; 9:16 vertical version for mobile
- Self-hosted MP4/WebM (H.264, 1080p) or Vimeo; autoplay disabled; lazy-loaded
- Closed captions required
- Maintains aspect ratio on all devices

---

### 11. Final CTA Section
**Requirements:**
- **Headline (DM Serif Display):** "Ready to Be Seen as the Expert You Already Are?"
- **Supporting Text:** "Spots fill [X] weeks out. Reserve your date with a $150 deposit and start showing up online the way your clients see you in person." `[USE ONLY TRUE AVAILABILITY]`
- **Dual CTAs:**
  - Primary: "Book Your Session" (large, white on Dusk/Mauve gradient)
  - Secondary: "Get the Free Prep Guide" (outline)
- **Trust Elements:** "Set pricing" • "Payment plans" • "No posing experience needed" • "14-day delivery"

**Visual Design:**
- Background: Full Golden Hour gradient, weighted toward Mauve/Dusk so white text passes WCAG AA (white text sits only on the `#8E5A6B` → `#4A3F5C` portion)
- Centered, max-width 800px; 150px top/bottom padding
- Buttons: 60px minimum height
- Fade-in on scroll

---

### 12. Footer
**Content Sections:**
- **Column 1: Brand:** Logo, tagline ("Personal brand photography for women who are great at what they do."), social icons (Instagram, TikTok, Facebook, Pinterest), © 2026 Daniella Beltram Photography
- **Column 2: Sessions:** Signature Brand Session, Mini Refresh, Content Day, Packages
- **Column 3: Resources:** Portfolio, Client Stories, Blog, Prep Guide, FAQ
- **Column 4: Studio:** About Daniella, Contact, Service Area (West Palm Beach, Boca Raton, Jupiter), Client Gallery Login
- **Column 5: Legal:** Privacy Policy, Terms of Service, Booking & Cancellation Policy, Image Usage License

**Newsletter Signup (Column 1):**
- Copy: "Monthly tips to look polished online, plus first dibs on open dates"
- Email input + "Subscribe" button

**Technical Specifications:**
- Background: Dusk `#4A3F5C` with Linen Cream text
- Desktop: 5 columns; tablet: 2–3; mobile: single column with collapsible accordions
- Padding: 80px top, 40px bottom; 14px text; Peach Glow `#F2C9A8` link hover
- Social icons: 24×24px

---

## Visual Style Guide
*(Source: Daniella Beltram Photography Brand Identity & Design System)*

### Color Palette
**Brand Gradient (Golden Hour):**
```css
background: linear-gradient(135deg, #F7E7D3 0%, #F2C9A8 17%, #E8A87C 33%, #D98A6B 50%, #C06C5E 66%, #8E5A6B 83%, #4A3F5C 100%);
```

**Primary Brand Colors:**
- Primary: Rose Clay `#C06C5E` (primary buttons, focus rings, key numbers)
- Secondary: Dusk `#4A3F5C` (footer, dark sections, headings accent)
- Accent: Golden Hour `#E8A87C` / Terracotta `#D98A6B` (highlights, icons, badges; never used for body text)
- Supporting: Linen Cream `#F7E7D3`, Peach Glow `#F2C9A8`, Mauve `#8E5A6B`

**Neutral Colors:**
- Background: `#FFFFFF` (light), `#1C1825` (dark, Dusk-tinted)
- Surface/Section alt: `#F5F3F0` (light), `#2A2433` (dark)
- Text Primary: `#1F2A44` (light), `#F7E7D3` (dark)
- Text Secondary: `#6B7280` (light), `#B8AFC2` (dark)
- Borders: `#E7E2DC` (light), `#3A3245` (dark)

**Semantic Colors:**
- Success: `#2E7D5B`
- Warning: `#B7791F`
- Error: `#C53030`
- Info: `#2B6CB0`

> Contrast check: white text on `#C06C5E` is about 3.9:1, which passes AA only for large/bold text (18px+ bold). Primary buttons use 16px semibold text, so use a darker Rose Clay `#A9574A` for button backgrounds, or 18px bold button text.

### Typography
**Font Families:**
- Headings (H1–H3, Display): "DM Serif Display", serif
- Body & UI (H4–H6, body, buttons): "Inter", sans-serif
- Mono: not required

**Type Scale:**
- Display: 64px desktop / 44px mobile, weight 400, line-height 1.1
- H1: 48px desktop / 36px mobile, weight 400 (DM Serif), line-height 1.15
- H2: 36px desktop / 28px mobile, weight 400 (DM Serif), line-height 1.2
- H3: 30px desktop / 24px mobile, weight 400 (DM Serif), line-height 1.25
- H4: 24px, Inter 600, line-height 1.3
- Body Large: 18px, 400, line-height 1.6
- Body: 16px, 400, line-height 1.6
- Small: 14px, 400, line-height 1.5
- Caption: 12px, Inter 500, uppercase, letter-spacing 0.08em, line-height 1.4

### Spacing System
**Base Unit:** 8px
**Scale:** 8, 16, 24, 32, 40, 48, 64, 80, 100, 120px

**Section Padding:** Desktop 120px • Tablet 80px • Mobile 60px
**Component Padding:** Large 40px • Medium 24px • Small 16px

### Component Styles

**Buttons:**
- **Primary:** Background `#A9574A` (hover `#94493E`), white text, radius 9999px (pill), padding 16px 32px, 16px/600, golden shimmer on hover, active scale 0.98
- **Secondary:** Transparent, 2px border `#4A3F5C`, text `#4A3F5C`, hover fill `rgba(74,63,92,0.08)`
- **Ghost/Text:** Transparent, `#A9574A` text, padding 16px 24px, hover underline

**Cards:**
- Background: White (light), `#2A2433` (dark)
- Border: 1px `#E7E2DC` (light), `#3A3245` (dark)
- Radius: 16px
- Shadow: `0 2px 12px rgba(74,63,92,0.08)` (light), `0 2px 12px rgba(0,0,0,0.35)` (dark)
- Padding: 32px; hover lifts 2px with a deeper shadow

**Input Fields:**
- Height 48px; 1px border `#D6CFC7`; radius 10px; padding 12px 16px; 16px text
- Focus: 2px Rose Clay ring with 2px offset; label floats up

**Iconography:**
- Heroicons outline, 2px stroke; 24px standard, 32px feature, 48px display
- Accent color: Terracotta `#D98A6B`; custom SVGs for camera/aperture brand marks

### Animation & Interactions
**Timing:** Fast 150ms • Medium 300ms • Slow 500ms
**Easing:** Default `cubic-bezier(0.4, 0.0, 0.2, 1)`; soft spring for cards (Framer Motion `stiffness: 200, damping: 24`)

**Common Animations:**
- Blur Fade: opacity 0 → 1, blur 6px → 0
- Slide up: translateY(20px) → 0
- Image hover: scale 1 → 1.02
- Button press: scale 0.98
- Shimmer: golden sweep across the primary CTA every 3s (disabled with reduced motion)

**Scroll Animations:** IntersectionObserver trigger, fade + slide up, 80–100ms stagger between siblings. All motion respects `prefers-reduced-motion`.

### Responsive Breakpoints
- Mobile: 0–767px
- Tablet: 768–1023px
- Desktop: 1024–1439px
- Large Desktop: 1440px+

**Container Max-widths:** Default 1200px • Wide 1400px • Narrow 900px

---

## Technical Requirements

### Stack
- React (functional components + hooks), Vite
- Tailwind CSS + DaisyUI (`goldenhour-light`, `goldenhour-dark` themes)
- Framer Motion (complex), Tailwind animations (simple)
- MagicUI (Blur Fade, Marquee, Bento Grid, Shimmer Button, Number Ticker, Border Beam), reactbits.dev (Split Text, Masonry, Tilted Card), 21st.dev (forms, nav, accordion)
- Heroicons
- Hosting: Netlify

### Performance
- Page load: < 3s on 3G
- First Contentful Paint: < 1.5s
- Largest Contentful Paint: < 2.5s (hero image preloaded)
- Time to Interactive: < 3.5s
- Lighthouse: > 90 in all categories

### Image Optimization (critical for a photography site)
- AVIF/WebP with JPEG fallback via `<picture>`
- Responsive `srcset` (480, 768, 1200, 1600, 2400w)
- Lazy-load everything below the fold; preload the hero image only
- Compression: ≤ 250KB for full-width photos, ≤ 120KB for gallery thumbnails, ≤ 50KB for graphics
- Blur-up placeholders (LQIP) to avoid layout shift
- Strip EXIF/GPS metadata from all published photos

### Code Architecture
```
/src
  /components
    /Navbar
    /Hero
    /ProblemSection
    /SolutionSection (BeforeAfterSlider)
    /WhatsIncluded
    /ROICalculator
    /ClientResults
    /Packages (PackageCard, PaymentToggle, ComparisonTable)
    /HowItWorks
    /BTSVideo
    /FinalCTA
    /Footer
    /shared (Button, Card, Input, Badge, SectionHeader)
  /data (packages.js, testimonials.js, faq.js)
  /hooks (useTheme, useReducedMotion)
```
- Content (packages, testimonials, FAQ) lives in `/data` so it can be edited without touching components
- Theme via React Context + DaisyUI `data-theme`; respects system preference with a manual toggle
- Code-split ROICalculator, BeforeAfterSlider and BTSVideo

### Accessibility (WCAG 2.1 AA)
- Semantic HTML5 landmarks; one H1; no skipped heading levels
- Descriptive alt text for every portfolio image (e.g. "Esthetician applying a facial mask to a client in a sunlit studio")
- Before/After slider: keyboard operable (arrow keys), `role="slider"` with `aria-valuenow`
- Marquee: pausable; static grid when reduced motion is on
- 4.5:1 contrast for body text, 3:1 for large text; light gradient colors never carry text
- Visible 2px Rose Clay focus rings on all interactive elements
- Captions on all video
- Tested with VoiceOver and NVDA

### SEO Requirements
- **Title (50–60 chars):** "Personal Brand Photographer Palm Beach | Daniella Beltram"
- **Meta description (150–160 chars):** "Personal brand photography for women business owners in West Palm Beach, Boca Raton & Jupiter. Guided sessions, 40 edited images, set pricing. Book today."
- Open Graph + Twitter Card tags with a branded share image (1200×630)
- **Structured data (JSON-LD):** `LocalBusiness` / `ProfessionalService` (name, area served, address/region, priceRange, sameAs social links), `Offer` for each package, `FAQPage`, `Review`/`AggregateRating` only with real reviews
- Local keywords: "brand photographer Boca Raton," "headshots West Palm Beach," "personal branding photography Jupiter FL"
- XML sitemap, robots.txt, Google Business Profile linked

### Analytics & Tracking
- Google Analytics 4 + Meta Pixel (for Instagram/TikTok retargeting)
- TikTok Pixel (optional)
- Event tracking:
  - Every "Book Your Session" click (tagged by section)
  - Package card selection + payment toggle use
  - ROI calculator interaction + "Email Me My Results" submits
  - Before/After slider drags
  - BTS video plays + 50%/100% completion
  - Prep guide downloads
  - Scroll depth (25/50/75/100%)
- UTM tracking for link-in-bio traffic (Instagram, TikTok)
- Heatmaps: Microsoft Clarity (free) or Hotjar

### Forms & Lead Capture
- **Booking flow (primary):** Routes to the booking/intake app. Package → date/time → intake (business type, brand colors/vibe, preferred locations, goals) → deposit payment.
- **Content Day Inquiry Form fields:**
  - Full Name (required)
  - Email (required, validated)
  - Business Name (required)
  - Business Type (dropdown: Esthetician/Skincare, Hair/Lash/Nails, Wellness/Fitness, Creative/Creator, Other)
  - Phone (optional)
  - Instagram handle (optional)
  - What are you hoping to create? (textarea, optional)
- **Prep Guide / ROI Results capture:** First name + email
- Real-time validation, loading state ("Saving your spot…"), success confirmation, error handling
- Privacy: link to Privacy Policy + consent checkbox for marketing emails
- Integrations: email platform `[Flodesk / Mailchimp / ConvertKit]`, payments `[Stripe]`, calendar `[Google Calendar]`

### Browser Support
- Chrome, Firefox, Safari, Edge (last 2 versions)
- Mobile Safari (iOS 15+), Chrome Mobile (Android 10+). Prioritize: most traffic arrives via the Instagram/TikTok in-app browsers, so test those specifically.

---

## Content Guidelines

### Voice & Tone
- **Warm and reassuring:** Talk like a trusted friend who happens to be an expert
- **Confident, not salesy:** Show proof; never pressure
- **Plain and human:** No photography jargon (aperture, RAW, focal length)
- **Empathy first, then outcome:** Name the frustration, then show the transformation
- **Proof-driven:** Real client results, real before/afters

### Copywriting Principles
1. **Lead with the outcome:** "Look as good online as you are in person" before "2-hour session"
2. **Use specific numbers:** "40 edited images in 14 days," not "lots of photos, fast"
3. **Handle objections head-on:** "Not photogenic?", "Is it worth $750?", "What do I wear?"
4. **Speak her language:** "on brand," "booked out," "show up online," "your girls," "glow"
5. **Reframe the cost:** Show photos as an investment ("2–3 new clients cover it")
6. **Show, don't tell:** Before/afters and client stories over adjectives
7. **Authentic urgency only:** Real availability ("3 dates left in January"), never fake countdowns

### Example Copy Snippets

**Hero Headline Options:**
- "Finally Look as Good Online as Your Work Is in Person"
- "Stop Losing Clients to a Feed That Doesn't Show What You Do"
- "Brand Photos That Make People Book, Not Scroll Past"

**Feature Description Example:**
"**Guided, No-Posing-Required Session:** Not a camera person? Perfect. Daniella directs you through natural moments doing what you love (your treatments, your space, your laugh), so you forget the camera's even there. You'll see yourself the way your clients do: calm, confident and clearly the expert."

**CTA Copy:**
- "Book Your Session" (not "Submit")
- "See If It Pays for Itself" (calculator)
- "Get the Free Prep Guide" (lead magnet)
- "Plan My Content Day" (premium inquiry)

---

## Development Handoff Notes

### Priority Order
1. Navbar + Hero
2. Problem + Solution (with the Before/After slider)
3. Packages (conversion critical) + booking flow link
4. What's Included
5. Client Results / testimonials
6. ROI Calculator
7. How It Works, BTS Video, Final CTA, Footer
8. Polish: animations, dark mode, image optimization pass

### Testing Checklist
- [ ] Responsive on all breakpoints, including Instagram/TikTok in-app browsers
- [ ] All CTAs route to the booking flow correctly
- [ ] Forms validate and submit; emails received
- [ ] ROI calculator math verified with test inputs
- [ ] Images optimized; LCP < 2.5s
- [ ] Accessibility audit passed (Lighthouse + manual keyboard test)
- [ ] Reduced-motion mode verified
- [ ] Cross-browser testing completed
- [ ] GA4 / Pixel events firing
- [ ] SEO meta + JSON-LD validated
- [ ] Dark mode consistent
- [ ] All `[PLACEHOLDERS]` replaced with real, verified content

### Design Assets Needed
- Logo/wordmark (SVG, light and dark)
- 30–50 portfolio images (high-res, model releases on file)
- 2–4 client before/after pairs (written permission)
- Real testimonials + client headshots (permission)
- Client business logos (SVG, permission)
- BTS video (MP4 H.264, 1080p; horizontal + vertical cuts) with captions
- Prep Guide PDF (lead magnet)
- Payment/security badges (SVG)
- Custom camera/aperture icons (SVG)

---

## Conversion Optimization Considerations

### A/B Testing Opportunities
1. Hero headline variants (pain-led vs. outcome-led)
2. Hero visual: image collage vs. BTS video loop
3. CTA copy: "Book Your Session" vs. "Reserve My Date"
4. Payment toggle default: Pay in Full vs. 3 Payments
5. Placement of the ROI calculator (before vs. after Packages)
6. Testimonial format: marquee vs. static grid

### Personalization Opportunities
- Industry-specific hero image/headline via UTM (`?for=esthetician`, `?for=salon`, `?for=wellness`)
- City-specific copy (Boca Raton vs. Jupiter vs. West Palm Beach)
- Returning visitors: swap the hero CTA to "Ready to Book? Pick Your Date"
- Link-in-bio visitors: short mobile-first path straight to Packages

### Exit-Intent Strategy
- Mobile: triggered on fast scroll-up/back; desktop: cursor leaving the viewport
- Offer: "Not ready to book? Get the Free Brand Photo Prep Guide: what to wear, how to prep your space, and 10 shots every service business needs."
- Shown once per session; respects reduced motion; easy to dismiss

---

## Success Metrics

### Primary KPIs
- **Booking click-through rate:** Target 4–6% of visitors
- **Completed bookings (deposit paid):** Target 1–2% of visitors
- **Email captures (prep guide + ROI):** Target 5–8% of visitors
- **Time on page:** 2+ minutes average
- **Bounce rate:** < 45% (link-in-bio traffic skews higher)
- **Scroll depth:** 50%+ reach Packages

### Secondary Metrics
- LCP and overall page speed
- Booking flow completion rate
- ROI calculator usage rate
- BTS video play and completion rate
- Before/After slider interaction rate
- Conversion rate by traffic source (Instagram, TikTok, Google, referral)

---

This PRD is designed to be specific enough for AI-assisted development tools (Cursor, Windsurf, Claude Code) while staying clear for human developers. Every section ties back to the Problem Aware avatar, Megan, and the Daniella Beltram Photography Brand Identity & Design System.
