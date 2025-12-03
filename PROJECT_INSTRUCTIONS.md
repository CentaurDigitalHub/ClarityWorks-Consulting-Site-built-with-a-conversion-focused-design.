# ClarityWorks Consulting - Project Replication Instructions

This document contains the detailed instructions and requirements used to build the ClarityWorks Consulting website. It is designed to allow you to replicate the site's specific design and functionality by following the exact prompts and rules provided during development.

## 1. Project Overview
**Name**: ClarityWorks Consulting
**Purpose**: A professional website for a boutique consulting firm specializing in workflow optimization and digital integration.
**Key Aesthetic**: "WOW" factor, premium, clean, sophisticated, using rich aesthetics and micro-animations.

## 2. Technology Stack
- **Structure**: HTML5 (Semantic)
- **Styling**: Vanilla CSS (No frameworks like Tailwind unless requested)
- **Interactivity**: Vanilla JavaScript
- **Fonts**:
    - Primary: 'Satoshi', sans-serif (Headings, UI elements)
    - Secondary: 'Merriweather', serif (Body text, quotes)

## 3. Detailed Component Instructions

### Header & Navigation
**Instructions provided:**
> "Refine the 'Let's Talk' button in the header. It should not have the neumorphic style anymore. Instead, apply the exact color scheme of the 'Book a Consultation' button (Teal background `#008080`, White text). Remove the icon from the button. Ensure it is properly aligned with the other navigation links and maintains sufficient spacing. Match the hover animation of the hero button (darker teal, slight scale up)."

**Implementation Details:**
- **Sticky Header**: Keeps the nav accessible.
- **"Let's Talk" Button**:
    - Class: `.header-cta.compact`
    - Background: `#008080`
    - Hover: `#004c4c`, Scale 1.1x
    - **NO** neumorphic shadows on this button.

### Hero Section
**Instructions provided:**
> "Update the hero section to replace the gradient background with the image `Images/ClarityWorks Hero.webp`. Ensure the text remains readable by adding a dark overlay (`rgba(0, 0, 0, 0.4)`). The CTA button 'Book a Consultation' should be teal with white text and have a 'boutique' shadow on hover."

### Service Cards (Signature Services)
**Instructions provided:**
> "Refine the service cards to have a sophisticated 'embossed' or neumorphic effect. Use the background color `#F5F4F0`. The box-shadow should be `8px 8px 16px #d1d0cc, -8px -8px 16px #ffffff` to create the raised look.
>
> Ensure the icons are prominent and visually appealing. Use the specific images:
> - Workflow Design: `Images/workflow design.webp`
> - Digital Integration: `Images/Digital Integration.webp`
> - Growth Systems: `Images/Growth .webp`
>
> On hover, the card should lift up (`translateY(-6px)`) and the shadow should increase to enhance the depth."

### Portfolio Section (Featured Projects)
**Instructions provided:**
> "Resize the project cards to be approximately 3/4 of their original size so they look more compact.
>
> Update the third project card:
> - **Remove**: 'Consulting Agency Demo'
> - **Add**: 'Financial / CFO Advisory' named **'Vantage Point Advisory'**.
> - **Image**: Generate/Use `Images/vantage-growth.png`.
> - **Description**: 'Designed repeatable client onboarding process with automated touchpoints, reducing onboarding time by 40% and improving client satisfaction scores.'
> - **Style**: Remove any grey borders or browser chrome from the mockup image."

**Grid Layout:**
- Desktop: 2 columns (`grid-template-columns: 1fr 1fr`).
- Tablet/Mobile: 1 column.

### Footer
**Instructions provided:**
> "Add a footer with the background color `#008080` (Teal). It should include the logo, navigation links (About, Services, Contact), and legal links (Terms, Privacy). The text should be white."

## 4. Design System Rules

### Color Palette
- **Primary Text**: `#333333` (Dark Grey)
- **Background**: `#ffffff` (White)
- **Brand Teal**: `#008080` (Teal)
- **Dark Teal (Hover)**: `#004c4c`
- **Light Grey (Backgrounds)**: `#F5F4F0` or `#f9f9f9`

### Typography
- **Headings**: Satoshi (Weights: 500, 600).
- **Body**: Merriweather (Weight: 400).
- **Quotes**: Merriweather Italic.

### Visual Effects
- **Shadows**: Use "boutique" shadows (e.g., `0 10px 20px rgba(0, 0, 0, 0.25)`) for depth on buttons.
- **Animations**: Smooth transitions (`0.3s ease`) on hover for buttons, cards, and links.

## 5. Feature Requirements

### Mobile Responsiveness
**Instructions provided:**
> "Make the site fully mobile responsive. On screens smaller than 600px, the navigation should collapse into a hamburger menu that slides down or fades in. The project grid should become a single column. Adjust padding to `40px 20px` for all sections."

### SEO & Meta Tags
**Instructions provided:**
> "Update `index.html` with improved SEO. Set the title to 'ClarityWorks Consulting – Simplify Your Business Workflows'. Add a meta description summarizing the business. Ensure `robots` are set to `index, follow`."

## 6. File Structure & Assets
To replicate, ensure these files exist:
- `index.html`, `style.css`, `script.js`
- `privacy.html`, `terms.html`
- `Images/` folder containing all `.webp` and `.png` assets listed above.
