# Design System: VaultVPN - Full Dark Luxury
**Project ID:** Stitch + Claude Code

## 1. Visual Theme & Atmosphere
The VaultVPN design system embodies a "Full Dark Luxury" aesthetic that combines military-grade security with premium digital craftsmanship. The overall atmosphere is sophisticated and futuristic, featuring a deep navy-to-black color palette (#0A0E14 to #10141A) that evokes the feeling of deep space or secure command centers. 

The design language emphasizes:
- Military precision with clean, structured layouts
- Premium materials through glass-morphism effects and subtle gradients
- Futuristic cyber-security aesthetic with glowing accents
- Asymmetric layouts that create dynamic visual interest
- Technical sophistication through detailed component hierarchies

## 2. Color Palette & Roles

### Primary Color System
- **Electric Cyan** (#00D1FF) - Primary action color, used for CTAs, active states, and key interactive elements
- **Deep Navy** (#10141A) - Main background color, creating the dark luxury foundation
- **Slate Gray** (#262A31) - Surface container color, providing subtle contrast for cards and panels

### Semantic Color Roles
- **Primary Container** (#00D1FF) - Used for prominent interactive elements, buttons, and key CTAs
- **Secondary Container** (#184F60) - Subtle interactive elements and secondary actions
- **Tertiary Container** (#FEB127) - Accent color for warnings or special notifications
- **Surface Bright** (#353940) - Elevated surface elements and hover states
- **Error Container** (#93000A) - Critical alerts and error states
- **Outline** (#859399) - Borders, dividers, and secondary text
- **On-Surface** (#DFE2EB) - Primary text color for optimal readability

### Gradient System
- **Hero Glow** - Radial gradient (600px circle) from rgba(0, 209, 255, 0.08) to transparent 80%
- **Mesh Background** - Radial grid pattern in rgba(133, 147, 153, 0.05) at 2px intervals

## 3. Typography Rules
- **Headline Font:** Space Grotesk (Bold, ExtraBold for titles and CTAs)
- **Body Font:** Manrope (Regular, Medium for content and labels)
- **Label Font:** Space Grotesk (SemiBold for navigation and tags)

### Font Usage Hierarchy
- **Display Headings:** Space Grotesk ExtraBold, tight tracking (-0.025em to -0.05em)
- **Section Headings:** Space Grotesk Bold, normal tracking
- **Body Text:** Manrope Regular, leading-relaxed (1.6)
- **Labels/Captions:** Manrope Medium or Space Grotesk SemiBold in uppercase
- **Technical Data:** Monospace font styling with Manrope Medium

## 4. Component Stylings

### Buttons
- **Primary Buttons:** Filled with Primary Container color (#00D1FF) on Surface Container background
- **Secondary Buttons:** Glass-morphism effect with rgba(255,255,255,0.05) background and white/10 border
- **Shape:** Generously rounded corners (0.75rem) with hover scaling effects
- **Interaction:** Scale transforms (95% to 105%) with glow effects on hover

### Cards/Containers
- **Glass Panels:** Background rgba(49, 53, 60, 0.4) with 20px backdrop blur
- **Surface Containers:** 
  - Lowest: #0A0E14 (root background)
  - Low: #181C22 (subtle surface elevation)
  - High: #262A31 (card backgrounds)
  - Highest: #31353C (hover states and active elements)
- **Borders:** Top-only borders in Primary/10 for floating cards
- **Corner Radius:** DEFAULT: 0.125rem, lg: 0.25rem, xl: 0.5rem, full: 0.75rem

### Inputs/Forms
- **Text Fields:** Surface Container Highest (#31353C) background with no border
- **Focus States:** Primary color ring with 50% opacity
- **Placeholder Text:** Outline color with 50% opacity
- **Search Fields:** Embedded search icon with left padding

### Navigation
- **Top Navigation:** Backdrop blur effect with slate-950/60 background
- **Side Navigation:** Surface Container Low (#181C22) with border-right
- **Active States:** Cyan text with bottom border indicator
- **Hover States:** Text color transitions with background subtle changes

## 5. Layout Principles

### Spacing System
- **Micro:** 4px-8px (component internals, icon spacing)
- **Minor:** 12px-16px (element padding, small gaps)
- **Major:** 24px-32px (section padding, component grouping)
- **Macro:** 40px-64px (section separation, hero spacing)
- **Mega:** 80px+ (major content sections, viewport padding)

### Grid System
- **Container Width:** Max 7xl (80rem) for optimal reading
- **Responsive Breakpoints:** 
  - Mobile: Single column layouts
  - Tablet: Split column layouts (sidebar/content)
  - Desktop: Multi-column bento grids
- **Asymmetrical Grids:** 12-column custom grids for feature sections

### Visual Hierarchy
- **Depth Layers:** 
  - Background (lowest elevation)
  - Surface containers (mid elevation)
  - Floating elements (high elevation)
  - HUD elements (highest elevation)
- **Shadow System:** Subtle drop shadows with blue/cyan tint for depth
- **Glow Effects:** Electric cyan glow for interactive elements and CTAs

### Motion & Micro-Interactions
- **Hover Transitions:** 300ms ease transitions for color and scale
- **Active States:** Scale transforms (95%) with immediate feedback
- **Loading States:** Pulse animations on primary colors
- **Data Visualization:** Smooth animated charts and graphs