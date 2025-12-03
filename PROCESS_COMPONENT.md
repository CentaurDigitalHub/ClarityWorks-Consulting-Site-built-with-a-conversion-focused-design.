# Process Component Instructions

These instructions detail how to implement the "Process.ClarityWorks" component, a step-by-step vertical list used for the Process section.

## 1. HTML Structure

Use the following HTML structure. The component uses a `section` with the ID `process`.

```html
<!-- Process.ClarityWorks Component -->
<section id="process" class="process-section">
    <h2 class="process-heading">Our Process</h2>
    <div class="process-steps">

        <!-- Step 1 -->
        <div class="process-step">
            <div class="step-number">01</div>
            <div class="step-content">
                <h3 class="step-title">Discovery</h3>
                <p class="step-description">
                    We begin by understanding your current workflows, pain points, and goals. This phase sets the foundation for everything that follows.
                </p>
            </div>
        </div>

        <!-- Step 2 -->
        <div class="process-step">
            <div class="step-number">02</div>
            <div class="step-content">
                <h3 class="step-title">Design</h3>
                <p class="step-description">
                    We architect streamlined processes and select the right digital tools to support your business model and team structure.
                </p>
            </div>
        </div>

        <!-- Step 3 -->
        <div class="process-step">
            <div class="step-number">03</div>
            <div class="step-content">
                <h3 class="step-title">Delivery</h3>
                <p class="step-description">
                    We implement the systems, train your team, and ensure everything runs smoothly — with clarity and confidence.
                </p>
            </div>
        </div>

    </div>
    <!-- Optional CTA (Not currently in original design, but standard style provided) -->
    <!-- <div class="process-cta-container">
        <button class="process-cta">Start Your Journey</button>
    </div> -->
</section>
```

## 2. CSS Styling

The following CSS replicates the exact styling found in the original design.

```css
/* PROCESS SECTION */
.process-section {
    padding: 80px 0;
    background-color: #f9f9f9;
}

.process-heading {
    font-family: var(--font-primary, 'Satoshi', sans-serif);
    font-size: 32px;
    color: #333333;
    text-align: center;
    margin-bottom: 60px;
    font-weight: 500;
}

.process-steps {
    display: flex;
    flex-direction: column;
    gap: 40px;
    max-width: 800px;
    margin: 0 auto;
    padding: 0 20px; /* Container padding */
}

/* Step Item */
.process-step {
    display: flex;
    gap: 20px;
    align-items: flex-start;
}

/* Step Number */
.step-number {
    font-family: var(--font-primary, 'Satoshi', sans-serif);
    font-weight: 600;
    font-size: 24px;
    color: #008080; /* Brand Teal */
    line-height: 1;
    min-width: 35px; /* Ensures alignment */
}

/* Step Content */
.step-content {
    flex: 1;
}

.step-title {
    font-family: var(--font-primary, 'Satoshi', sans-serif);
    font-weight: 600;
    font-size: 20px;
    color: #333333;
    margin-bottom: 10px;
}

.step-description {
    font-family: var(--font-secondary, 'Merriweather', serif);
    font-size: 16px;
    color: #333333;
    line-height: 1.6;
}

/* Optional CTA Styling (Standard Button) */
.process-cta-container {
    text-align: center;
    margin-top: 60px;
}

.process-cta {
    background-color: #008080;
    color: #ffffff;
    padding: 14px 28px;
    font-family: var(--font-primary, 'Satoshi', sans-serif);
    font-size: 16px;
    font-weight: 600;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.process-cta:hover {
    background-color: #004c4c;
    transform: scale(1.05);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

/* Responsive Adjustments */
@media (max-width: 900px) {
    .process-section {
        padding: 60px 0;
    }
    
    .process-heading {
        font-size: 28px;
        margin-bottom: 40px;
    }
}

@media (max-width: 600px) {
    .process-section {
        padding: 40px 0;
    }

    .process-heading {
        font-size: 26px;
    }

    .process-steps {
        gap: 30px;
    }

    .step-number {
        font-size: 20px;
    }

    .step-title {
        font-size: 18px;
    }

    .step-description {
        font-size: 15px;
    }
}
```

## 3. Layout Specifications

### Typography
- **Heading**: Satoshi, 32px, #333333, Centered.
- **Step Number**: Satoshi, 24px, #008080, Bold (600).
- **Step Title**: Satoshi, 20px, #333333, Bold (600).
- **Description**: Merriweather, 16px, #333333, Line-height 1.6.

### Spacing
- **Section Padding**: 80px (Top/Bottom).
- **Step Gap**: 40px (Vertical space between steps).
- **Column Gap**: 20px (Space between number and text).
- **Max Width**: 800px (Centered container).

### Mobile Behavior
- **Stacking**: The steps retain their side-by-side layout (Number + Text) even on mobile, as the number is small enough to fit.
- **Padding**: Reduces to 40px on mobile screens (<600px).
