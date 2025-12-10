# Design Guidelines: JEE Mains Mock Test Application

## Design Approach

**Hybrid Reference-Based Approach**: Drawing from NTA JEE Mains official interface for test-taking sections and Mathongo Quizzer for analytics dashboards. This combines professional educational authority with engaging data visualization.

## Core Design Principles

1. **Functional Clarity**: Every interface element serves a clear purpose - no decorative distractions during test-taking
2. **Visual Hierarchy**: Test interface prioritizes content (questions), analytics prioritizes insights (charts/metrics)
3. **Contextual Design**: Serious, focused aesthetics for testing; vibrant, encouraging visuals for analytics
4. **Progressive Disclosure**: Complex features revealed as needed, never overwhelming

## Typography System

**Primary Font**: Inter (via Google Fonts CDN)
- Headings: 600-700 weight, sizes from text-lg to text-3xl
- Body: 400 weight, text-base (16px)
- Data/Metrics: 500-600 weight for emphasis

**Secondary Font**: JetBrains Mono (for numerical inputs, question numbers, timer)
- Monospaced clarity for numbers and codes

**Hierarchy**:
- Page Titles: text-2xl to text-3xl, font-semibold
- Section Headers: text-xl, font-semibold
- Cards/Components: text-lg, font-medium
- Body Text: text-base, font-normal
- Captions/Meta: text-sm, font-normal

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16
- Component padding: p-4, p-6, p-8
- Section margins: mb-8, mb-12, mb-16
- Grid gaps: gap-4, gap-6, gap-8
- Consistent rhythm throughout

**Container Strategy**:
- Full viewport interfaces (Test): w-full h-screen
- Dashboards: max-w-7xl mx-auto with px-6
- Modals: max-w-2xl to max-w-4xl

## Component Library

### 1. PDF Upload Interface

**Layout**: Centered card-based design (max-w-4xl)
- Drag-drop zone: Large dashed border, rounded-lg, p-12
- Upload icon (from Heroicons): 64px size, centered
- File list: Grid of uploaded files with thumbnails
- Progress bars: Full-width with percentage

**Components**:
- Primary CTA: "Upload PDF/Images" - large, prominent
- File preview cards: Grid layout (grid-cols-2 lg:grid-cols-3)
- Processing status: Linear progress with animated pulse

### 2. Question Cropping & Organization Interface

**Layout**: Split-screen design
- Left panel (60%): Image canvas with cropped questions in grid
- Right panel (40%): Controls and organization tools

**Components**:
- Question thumbnails: Card grid (grid-cols-3 gap-4)
- Bounding box editor: Visual overlay with drag handles
- Section assignment: Dropdown with subject badges
- Drag-drop reordering: Visual lift effect on drag

### 3. Test Interface (Primary Focus)

**Layout**: Fixed three-panel layout (no scrolling)
- Header: h-16, fixed top, shadow-sm
- Left Sidebar: w-72, fixed, h-[calc(100vh-4rem)]
- Main Content: flex-1, centered question display
- All panels non-scrollable for distraction-free testing

**Question Palette**:
- Grid: grid-cols-5 gap-2 (25 questions per subject view)
- Question buttons: Square aspect-ratio, text-sm, font-medium
- Status indicators: Background-based (no borders clutter)
  - Answered: Solid fill
  - Not Answered: Outlined only
  - Marked for Review: Distinct pattern
  - Not Visited: Neutral state

**Question Display**:
- Image container: max-w-4xl, centered, shadow-lg
- Zoom controls: Floating toolbar (top-right of image)
- Options: Radio buttons below image, large touch targets (min-h-12)
- Navigation: Fixed footer with Previous/Next buttons

**Timer**:
- Prominent display: text-3xl, font-mono, tabular-nums
- Warning states: Visual urgency without alarm

### 4. Answer Key Upload Modal

**Layout**: Modal overlay (max-w-3xl)
- Tab navigation: Three tabs (Image/PDF/Manual)
- Upload zone: Similar to PDF upload but compact
- Review grid: Two-column layout (uploaded image | extracted data)

**Components**:
- Confidence badges: Pill-shaped, inline with answers
- Editable grid: Click-to-edit with validation
- Side-by-side comparison: 50/50 split for verification

### 5. Analytics Dashboard (Visual Impact)

**Layout**: Multi-section scrollable page
- Hero stats: Full-width banner with key metrics (h-48)
- Subject cards: Grid (grid-cols-1 md:grid-cols-3 gap-6)
- Charts section: Mixed grid (some full-width, some 2-col)
- Time analysis: Dedicated section with detailed tables

**Components**:

**Score Cards**: 
- Large number display: text-5xl to text-6xl, font-bold
- Supporting metrics: text-sm below in muted text
- Radial progress rings: Visual score representation
- Card style: Elevated with shadow-md, rounded-xl, p-8

**Charts** (using Recharts):
- Pie chart: 300px diameter, legend right-aligned
- Bar charts: Horizontal bars for subject comparison
- Radar chart: 6-axis performance view
- Scatter plot: Time vs accuracy correlation
- Use consistent visual language across all charts

**Time Analysis Table**:
- Sticky header row
- Alternating row backgrounds for readability
- Sortable columns with visual indicators
- Difficulty badges inline (Easy/Medium/Hard pills)
- Time deviation indicators (+/- from 3min benchmark)

### 6. Question Review Page

**Layout**: Similar to test interface but with solution overlay
- Left: Question palette (narrower, w-64)
- Center: Question + solution in stacked layout
- Comparison cards: Your answer vs Correct answer side-by-side

**Components**:
- Status icons: Large checkmarks/crosses (48px)
- Solution cards: Elevated, distinct from question display
- Time analytics panel: Compact metrics below solution
- Filter sidebar: Collapsible with checkbox groups

### 7. Test Library

**Layout**: Card grid with sidebar filters
- Grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Sidebar: w-64, sticky filters

**Components**:
- Test cards: Aspect ratio 3:2, hover elevation
- Card content: Test name, date, score badge, quick actions
- Folder structure: Nested list with expand/collapse
- Search bar: Prominent at top with icon

## Animations

Use sparingly and purposefully:
- Hover states: Subtle scale (scale-105) or elevation changes
- Modal entry: Fade + scale from center (duration-200)
- Tab switches: Crossfade only (duration-150)
- Loading states: Skeleton screens with pulse
- **NO animations during test-taking** - static, focused interface

## Icons

**Library**: Heroicons (via CDN) - outline style for most, solid for emphasis
- Navigation: 24px
- Buttons: 20px
- Status indicators: 16px
- Large feature icons: 48px

## Accessibility

- Minimum touch target: 44px (except question palette squares: 36px acceptable)
- Focus rings: ring-2 ring-offset-2 throughout
- Keyboard navigation: Full support in test interface
- ARIA labels: All interactive elements
- Sufficient contrast: WCAG AA minimum

## Images

**Hero Section**: No traditional hero - this is a utility app
- Test interface: Question images are the primary visual content
- Analytics: Charts and data visualizations are the "hero"
- Upload interface: Illustration/icon representing PDF upload (non-critical)

**Question Images**:
- Display with proper aspect ratio preservation
- Lazy loading for performance
- Placeholder while loading: Skeleton with subject-appropriate placeholder

**Visual Assets**:
- Difficulty badges: Colored pills (green/yellow/red)
- Subject icons: Small icons next to subject names
- Progress indicators: Rings, bars, linear tracks

This design system balances professional educational aesthetics with engaging data visualization, ensuring focused test-taking and insightful analytics review.