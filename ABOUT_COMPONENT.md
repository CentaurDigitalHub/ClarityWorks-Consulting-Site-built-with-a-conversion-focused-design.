# About Component Instructions

These instructions detail how to implement the "About.ClarityWorks" component, a reusable two-column layout for the About section.

## 1. HTML Structure

Use the following HTML structure. The component uses a `section` with the class `about-clarity-works`.

```html
<!-- About.ClarityWorks Component -->
<section class="about-clarity-works" id="about">
    <div class="container">
        <div class="about-content">
            <h2 class="about-title">About ClarityWorks</h2>
            <div class="about-body">
                <p>
                    ClarityWorks Consulting helps small businesses streamline operations, adopt digital tools, and build scalable systems. We specialize in simplifying workflows, improving team alignment, and unlocking growth through strategic process design.
                </p>
            </div>
            <!-- Optional Quote -->
            <blockquote class="about-quote">
                <p>“When your operations are clear, your business can move with confidence.”</p>
            </blockquote>
            <!-- Optional CTA -->
            <a href="#process" class="about-cta">Explore Our Process &rarr;</a>
        </div>
        <div class="about-image">
            <img src="../../images/about/about-clarityworks.webp" alt="ClarityWorks Consulting Team" width="520" height="400" loading="lazy" decoding="async">
        </div>
    </div>
</section>
```

## 2. CSS Styling

Add the following CSS to your stylesheet. This is scoped to `.about-clarity-works` to avoid conflicts.

```css
/* ABOUT SECTION */
.about-clarity-works {
    padding: 80px 0;
    background-color: #f9f9f9; /* Matches existing site background */
}

.about-clarity-works .container {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
    padding: 0 20px;
}

.about-clarity-works .about-content {
    flex: 1;
    text-align: left;
}

.about-clarity-works .about-image {
    flex: 1;
    display: flex;
    justify-content: flex-end;
}

.about-clarity-works .about-image img {
    max-width: 520px;
    width: 100%;
    height: auto;
    border-radius: 8px;
    display: block;
}

/* Typography */
.about-clarity-works .about-title {
    font-family: var(--font-primary, 'Satoshi', sans-serif);
    font-size: 32px;
    color: var(--primary-color, #333333);
    margin-bottom: 20px;
}

.about-clarity-works .about-body {
    font-family: var(--font-secondary, 'Merriweather', serif);
    font-size: 18px;
    color: var(--primary-color, #333333);
    line-height: 1.6;
    margin-bottom: 20px;
}

/* Quote */
.about-clarity-works .about-quote {
    font-family: var(--font-secondary, 'Merriweather', serif);
    font-style: italic;
    font-size: 20px;
    color: var(--primary-color, #333333);
    margin: 30px 0;
    border-left: 4px solid #008080;
    padding-left: 20px;
}

.about-clarity-works .about-quote p {
    margin: 0;
}

/* CTA Link */
.about-clarity-works .about-cta {
    display: inline-block;
    font-family: var(--font-primary, 'Satoshi', sans-serif);
    font-weight: 600;
    color: #008080;
    text-decoration: none;
    transition: color 0.3s ease;
}

.about-clarity-works .about-cta:hover {
    color: #004c4c;
}

/* Responsive Adjustments */
@media (max-width: 900px) {
    .about-clarity-works .container {
        flex-direction: column-reverse; /* Image above text */
        text-align: center;
    }

    .about-clarity-works .about-content {
        text-align: center;
    }

    .about-clarity-works .about-image {
        justify-content: center;
        width: 100%;
    }

    .about-clarity-works .about-image img {
        max-width: 100%;
    }

    .about-clarity-works .about-title {
        font-size: 28px;
    }
}

@media (max-width: 600px) {
    .about-clarity-works {
        padding: 40px 0; /* Tighten section padding */
    }

    .about-clarity-works .container {
        gap: 24px;
    }

    .about-clarity-works .about-body {
        font-size: 16px;
    }
}
```

## Note on Image Path
The requested image path `../../images/about/about-clarityworks.webp` is included in the HTML. Ensure this path is correct relative to your HTML file location, or adjust it to `Images/About.webp` if using the current directory structure.
