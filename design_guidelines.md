# DR Ease - Design Guidelines

## Design Approach

**Reference-Based Design: Oladoc-Inspired Healthcare Platform**

We're taking direct inspiration from Oladoc's proven healthcare interface design, which prioritizes:
- **Accessibility First**: Simple, intuitive navigation for all demographics and tech literacy levels
- **Trust & Professionalism**: Clean, medical-grade aesthetic that builds patient confidence
- **Efficiency**: Minimal clicks to complete booking tasks
- **Information Clarity**: Transparent display of doctor credentials, fees, and availability

**Key Design Principles:**
1. Clean, uncluttered layouts with generous breathing room
2. Icon-driven navigation for visual recognition
3. Card-based information architecture
4. Prominent search and filtering capabilities
5. Mobile-first responsive approach

---

## Typography System

**Font Family:**
- Primary: 'Inter' or 'DM Sans' from Google Fonts (modern, clean, highly legible)
- Fallback: system-ui, -apple-system, sans-serif

**Type Scale:**
- **Hero/H1**: text-4xl md:text-5xl lg:text-6xl, font-bold
- **H2 (Section Headers)**: text-3xl md:text-4xl, font-bold
- **H3 (Card Titles)**: text-xl md:text-2xl, font-semibold
- **H4 (Subsections)**: text-lg md:text-xl, font-semibold
- **Body Large**: text-base md:text-lg, font-normal
- **Body Regular**: text-sm md:text-base, font-normal
- **Small/Caption**: text-xs md:text-sm, font-normal
- **Button Text**: text-sm md:text-base, font-medium

**Line Height:**
- Headlines: leading-tight (1.25)
- Body text: leading-relaxed (1.625)
- Small text: leading-normal (1.5)

---

## Layout & Spacing System

**Container Strategy:**
- Max-width container: max-w-7xl mx-auto
- Content sections: max-w-6xl mx-auto
- Text content: max-w-4xl mx-auto
- Forms: max-w-2xl mx-auto

**Spacing Primitives (Tailwind units):**
We'll use a consistent set of spacing values: **2, 3, 4, 6, 8, 12, 16, 20, 24, 32**

**Section Spacing:**
- Section padding (mobile): py-12 px-4
- Section padding (desktop): py-20 md:py-24 lg:py-32 px-6
- Section gaps: space-y-12 md:space-y-16 lg:space-y-20

**Component Spacing:**
- Card padding: p-4 md:p-6
- Card gaps: gap-4 md:gap-6
- Button padding: px-6 py-3 (medium), px-8 py-4 (large)
- Input padding: px-4 py-3
- Icon-text gaps: gap-2 md:gap-3

**Grid Systems:**
- Specialty icons grid: grid-cols-3 md:grid-cols-4 lg:grid-cols-7 gap-4 md:gap-6
- Doctor cards grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Feature cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8

---

## Component Library

### Navigation Header
- Sticky top navigation: sticky top-0 z-50
- Two-tier structure:
  - Top bar: City selector dropdown (left), Helpline button (right)
  - Main nav: Logo (left), Search bar (center), Sign In / Dashboard link (right)
- Height: h-16 md:h-20 for main nav, h-10 md:h-12 for top bar
- Logo: h-8 md:h-10

### Hero Section
- Height: Full viewport on desktop (min-h-screen), natural height on mobile
- Two-column layout on desktop (60/40 split): Search panel left, illustration/image right
- Large hero heading with supporting tagline
- Stats bar below search (e.g., "25K+ doctors, 50M+ patients served")
- Search bar specifications:
  - Large size: h-14 md:h-16
  - Rounded: rounded-xl md:rounded-2xl
  - Combined city selector + search input + search button
  - Placeholder: "Search doctors, specialties, or conditions"

### Specialty Browser Section
- Section heading: "Find Doctors by Specialty" or "Consult Best Doctors Online"
- Icon grid layout (see grid system above)
- Each specialty card:
  - Icon container: w-16 h-16 md:w-20 md:h-20, rounded-2xl
  - Icon size: w-10 h-10 md:w-12 h-12
  - Label below icon: text-sm md:text-base, font-medium, text-center
  - Hover effect: slight scale and elevation change
  - Padding: p-4 md:p-6

### Service Cards (Online Consultation, In-Clinic, Labs, etc.)
- Card structure: Horizontal cards on mobile, vertical on tablet+
- Image/illustration area: h-32 md:h-40
- Content padding: p-4 md:p-6
- Rounded corners: rounded-xl md:rounded-2xl
- Title: text-lg md:text-xl font-semibold
- Description: text-sm md:text-base
- Hover state: Subtle elevation and scale

### Doctor Profile Cards
- Card structure: Vertical card with clear sections
- Profile photo: w-20 h-20 md:w-24 md:h-24, rounded-full
- Information hierarchy:
  1. Doctor name: text-lg md:text-xl font-semibold
  2. Specialty: text-sm md:text-base
  3. Credentials: text-xs md:text-sm
  4. Rating display: Stars + count (e.g., "4.8 (234 reviews)")
  5. Consultation fee: text-base md:text-lg font-semibold
  6. Availability badge: "Available Today" or "Next: Tomorrow 2 PM"
- CTA buttons: "Book Appointment" (primary), "View Profile" (secondary)
- Card padding: p-4 md:p-6
- Card border/shadow: Subtle border or soft shadow

### Search & Filters Panel
- Sticky sidebar on desktop: sticky top-24
- Mobile: Collapsible filter drawer
- Filter groups:
  - Specialty dropdown
  - Fee range slider
  - Availability (checkboxes: Today, Tomorrow, This Week)
  - Rating filter (4+ stars, etc.)
  - Gender preference
- Each filter group: mb-6 md:mb-8
- Apply/Clear buttons at bottom

### Appointment Booking Modal/Page
- Modal overlay with centered content or full-page on mobile
- Width: max-w-2xl on desktop
- Three-step process: Date → Time → Confirm
- Date picker: Calendar grid layout
- Time slots: Grid of available times, 2-3 columns
- Slot button: px-4 py-3, rounded-lg
- Patient details form fields: Full width, stacked vertically

### Patient Dashboard
- Sidebar navigation (desktop) or tab navigation (mobile)
- Sections:
  - Upcoming Appointments
  - Past Appointments
  - Favorite Doctors
  - Medical Records (if applicable)
- Appointment cards: Horizontal layout showing doctor photo, details, date/time, status
- Status badges: "Confirmed", "Completed", "Cancelled"

### Footer
- Three-column layout (desktop): Company info, Quick Links, Contact/Download
- Single column (mobile): Stacked sections
- Padding: py-12 md:py-16
- Footer links: Grouped by category (Patients, Doctors, Company, Legal)
- App download buttons: Prominent placement with store badges
- Social media icons: Icon size w-6 h-6, horizontal row

### Buttons
- Primary CTA: px-6 py-3 md:px-8 md:py-4, rounded-lg md:rounded-xl, font-medium
- Secondary: Same padding, different treatment
- Icon buttons: p-2 md:p-3, rounded-lg
- Helpline button (top bar): Prominent, high-contrast treatment

### Form Inputs
- Height: h-12 md:h-14
- Padding: px-4 py-3
- Rounded: rounded-lg
- Border width: border-2 for focus states
- Label above input: text-sm md:text-base font-medium, mb-2
- Error messages: text-xs md:text-sm, mt-1

### Badges & Tags
- Small: px-3 py-1 text-xs, rounded-full
- Medium: px-4 py-2 text-sm, rounded-full
- Use for: Availability status, specialty tags, ratings

---

## Images

### Hero Section Image
**Placement:** Right side of hero (40% width on desktop), below search on mobile
**Description:** Professional medical illustration or photo showing:
- Modern doctor with tablet/digital device OR
- Happy patient-doctor interaction in contemporary setting OR
- Abstract medical/healthcare themed illustration with friendly aesthetic
**Style:** Clean, modern, optimistic tone. Avoid overly clinical imagery.
**Treatment:** May have subtle gradient overlay or soft rounded corners (rounded-2xl)

### Specialty Section Icons
**Source:** Use Heroicons or Font Awesome medical icon set
**Specifications:**
- Consistent icon style throughout
- Medical-themed icons: stethoscope, heart, brain, tooth, etc.
- Each specialty has dedicated recognizable icon

### Service Card Images
**Placement:** Top portion of each service card
**Descriptions:**
- **Online Consultation:** Doctor on video call or laptop with stethoscope
- **In-Clinic Appointments:** Modern clinic interior or doctor's office
- **Lab Tests:** Laboratory setting or test tubes/medical equipment
- **Medicines:** Pharmacy or medicine bottles in organized setting
**Style:** Bright, clean, modern photography or illustrations

### Doctor Profile Photos
**Placeholder Strategy:** Use placeholder service (like UI Faces or generated avatars) or photo slots
**Specifications:** Professional headshots, diverse representation, friendly expressions
**Treatment:** Always rounded-full, consistent sizing

### Trust/Partner Logos
**Section:** "Our Partners" or "As Seen In" section
**Treatment:** Grayscale or muted, arranged in grid, max-h-12 md:max-h-16

---

## Page Structures

### Landing Page Flow
1. **Hero**: Search + key stats + hero image
2. **Service Cards**: 3-4 main services (Online, In-Clinic, Labs, Medicines)
3. **Specialty Browser**: Icon grid of medical specialties
4. **Search by Condition**: Text links or small cards for common conditions
5. **Trust Section**: Partner logos or "As Seen In" news
6. **Testimonials**: 3-column carousel of patient reviews
7. **App Download CTA**: Centered with app store buttons
8. **Footer**: Comprehensive with city/specialty links

### Doctor Listings Page
1. **Search/Filter Header**: Sticky search bar
2. **Two-column layout**: Filters sidebar (left, 25%), Doctor cards (right, 75%)
3. **Results count**: "Showing X doctors in [City] for [Specialty]"
4. **Sorting options**: Dropdown for sorting by availability, fees, rating
5. **Pagination** or infinite scroll at bottom

### Doctor Profile Page
1. **Doctor header card**: Photo, name, credentials, ratings, availability
2. **Quick booking section**: Sticky or prominent CTA
3. **Tabs**: About, Services, Reviews, Availability
4. **Review section**: Star ratings with written reviews
5. **Related doctors**: "Similar specialists" carousel

### Booking Flow
1. **Step indicator**: Progress dots or steps (1/3, 2/3, 3/3)
2. **Date selection**: Calendar view
3. **Time selection**: Available slot grid
4. **Patient information**: Form with name, contact, reason for visit
5. **Confirmation**: Summary with edit options and final confirm button

---

**Critical Implementation Notes:**
- Mobile-first: Design smallest screen first, enhance for larger screens
- Touch targets: Minimum 44x44px for all interactive elements on mobile
- Loading states: Include skeleton screens for card grids
- Empty states: Friendly messages with actionable suggestions when no results
- Accessibility: Ensure proper heading hierarchy, focus states, and ARIA labels throughout