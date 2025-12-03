# Hero Component Instructions

These instructions detail how to implement the "Hero.ClarityWorks" component, a reusable hero section with a background image, overlay, and call-to-action.

## 1. HTML Structure

Use the following HTML structure. The component uses a `section` with the class `hero-clarity-works`.

```html
<!-- Hero.ClarityWorks Component -->
<section class="hero-clarity-works" id="hero">
    <div class="hero-overlay"></div>
    <div class="hero-content">
        <h1 class="hero-title">Clarity in your workflows, growth in your results.</h1>
        <p class="hero-tagline">
            We help small businesses simplify operations, integrate digital tools, and focus on what matters most.
        </p>
        <!-- Customizable CTA Link -->
        <a href="#contact" class="hero-cta">Book a Consultation</a>
    </div>
</section>
```

## 2. CSS Styling

Add the following CSS to your stylesheet. This includes layout, typography (Satoshi), overlay, and responsive adjustments.

```css
/* Hero Component Container */
.hero-clarity-works {
    height: 100vh;
    background: url('Images/ClarityWorks Hero.webp') center center / cover no-repeat;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    color: white;
    text-align: center;
    padding: 80px;
    position: relative;
}

/* Overlay Logic */
.hero-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.4); /* Adjust opacity or change to gradient here */
    z-index: 1;
}

/* Content Wrapper */
.hero-content {
    position: relative;
    z-index: 2;
}

/* Typography */
.hero-title {
    font-family: 'Satoshi', sans-serif;
    font-weight: 600;
    font-size: 40px;
    color: #ffffff;
    margin-bottom: 20px;
}

.hero-tagline {
    font-family: 'Satoshi', sans-serif;
    font-size: 20px;
    max-width: 600px;
    margin: 0 auto 30px auto; /* Center align and add bottom margin */
    color: #ffffff;
}

/* CTA Button */
.hero-cta {
    display: inline-block;
    background-color: #008080;
    color: #ffffff;
    padding: 14px 28px;
    font-family: 'Satoshi', sans-serif;
    font-size: 16px;
    font-weight: 600;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    text-decoration: none;
    transition: all 0.3s ease;
}

/* CTA Hover Effect */
.hero-cta:hover {
    background-color: #004c4c; /* Darker teal */
    color: #ffffff;
    transform: scale(1.1);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.25);
    letter-spacing: 1px;
}

/* Responsive Adjustments */
@media (max-width: 900px) {
    .hero-clarity-works {
        padding: 60px 40px;
        height: auto;
        min-height: 70vh;
    }

    .hero-title {
        font-size: 32px;
    }

    .hero-tagline {
        font-size: 18px;
    }
}

@media (max-width: 600px) {
    .hero-clarity-works {
        padding: 40px 20px;
        min-height: 60vh;
    }

    .hero-title {
        font-size: 24px;
        line-height: 1.3;
    }

    .hero-tagline {
        font-size: 16px;
        max-width: 100%;
    }

    .hero-cta {
        padding: 12px 24px;
        font-size: 15px;
    }
}
```

## 3. Assets Required

Ensure the following image is present in your `Images/` directory:
- `Images/ClarityWorks Hero.webp`
