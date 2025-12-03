# Service Cards Component Instructions

These instructions detail how to build and style the "Signature Services" cards used in the ClarityWorks Consulting website.

## 1. HTML Structure

Use the following HTML structure for the service cards. The container should be a flex container (e.g., inside a section with `display: flex`).

```html
<!-- Service Card 1: Workflow Design -->
<div class="signature-card workflow">
    <div class="card-icon-wrapper">
        <img src="Images/workflow design.webp" class="card-icon" alt="Workflow Design icon" data-format="vector" />
    </div>
    <h3 class="card-title">Workflow Design</h3>
    <p class="card-description">
        We map and optimize your internal processes to reduce friction, improve clarity, and support scalable growth.
    </p>
</div>

<!-- Service Card 2: Digital Integration -->
<div class="signature-card digital">
    <div class="card-icon-wrapper">
        <img src="Images/Digital Integration.webp" class="card-icon" alt="Digital Integration icon" data-format="vector" />
    </div>
    <h3 class="card-title">Digital Integration</h3>
    <p class="card-description">
        We help you adopt the right digital tools and connect them seamlessly into your operations for efficiency and insight.
    </p>
</div>

<!-- Service Card 3: Growth Systems -->
<div class="signature-card growth">
    <div class="card-icon-wrapper">
        <img src="Images/Growth .webp" class="card-icon" alt="Growth Systems icon" data-format="vector" />
    </div>
    <h3 class="card-title">Growth Systems</h3>
    <p class="card-description">
        We design repeatable systems that support your business goals, from client onboarding to performance tracking.
    </p>
</div>
```

## 2. CSS Styling

Add the following CSS to your stylesheet to style the cards. This includes the neumorphic effect, typography, and responsive adjustments.

```css
/* Card container */
.signature-card {
    background: #F5F4F0;
    border-radius: 24px;
    padding: 60px 40px;
    /* Neumorphic "carved/raised" effect */
    box-shadow:
        8px 8px 16px #d1d0cc,
        -8px -8px 16px #ffffff;
    border: 1px solid rgba(255, 255, 255, 0.4);
    text-align: center;
    transition: transform .3s ease, box-shadow .3s ease;
    max-width: 360px;
    min-width: 280px;
    flex: 1;
}

/* Icon wrapper creates visual weight without resizing file */
.card-icon-wrapper {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 120px;
    width: 100%;
    background: transparent;
    border-radius: 0;
    padding: 0;
    margin-bottom: 30px;
}

/* Force consistent visible height for icons (best visual size) */
.card-icon {
    height: 120px;
    /* target visual height across all icons */
    width: auto;
    display: block;
    margin: 0 auto;
    transition: transform .3s ease, filter .3s ease;
    image-rendering: -webkit-optimize-contrast;
    filter: drop-shadow(4px 6px 8px rgba(0, 0, 0, 0.15));
}

/* Per-card override if a single asset still looks off */
.signature-card.growth .card-icon {
    height: 92px;
}

.signature-card.digital .card-icon {
    height: 120px;
    filter: saturate(1.05) contrast(1.02) drop-shadow(4px 6px 8px rgba(0, 0, 0, 0.15));
}

.signature-card.workflow .card-icon {
    height: 120px;
}

/* Typography */
.card-title {
    font-size: 1rem;
    font-weight: 900;
    color: #1a1a1a;
    margin: 24px 0 12px;
    text-transform: uppercase;
    letter-spacing: 1.2px;
}

.card-description {
    font-size: 0.95rem;
    font-weight: 400;
    color: #555;
    max-width: 240px;
    margin: 0 auto;
    line-height: 1.6;
}

/* Hover micro-interaction */
.signature-card:hover {
    transform: translateY(-6px);
    box-shadow:
        12px 12px 20px #d1d0cc,
        -12px -12px 20px #ffffff;
    border-color: rgba(255, 255, 255, 0.8);
}

.signature-card:hover .card-icon {
    transform: translateY(-4px) scale(1.05);
    filter: drop-shadow(8px 12px 16px rgba(0, 0, 0, 0.2));
}

/* Responsive adjustments */
@media (max-width: 900px) {
    .signature-card {
        padding: 36px 22px;
    }

    .card-icon {
        height: 76px;
        margin-bottom: 18px;
    }

    .card-title {
        font-size: 1.15rem;
    }

    .card-description {
        max-width: 280px;
        font-size: .95rem;
    }
}

@media (max-width: 480px) {
    .signature-card {
        padding: 28px 18px;
    }

    .card-icon {
        height: 64px;
    }

    .card-title {
        font-size: 1rem;
    }

    .card-description {
        max-width: 220px;
        font-size: .92rem;
    }
}
```

## 3. Assets Required

Ensure the following images are present in your `Images/` directory:
- `Images/workflow design.webp`
- `Images/Digital Integration.webp`
- `Images/Growth .webp`
