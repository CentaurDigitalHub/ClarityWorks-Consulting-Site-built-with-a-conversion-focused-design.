# Portfolio (Featured Projects) Component Instructions

These instructions detail how to build and style the "Featured Projects" portfolio section used in the ClarityWorks Consulting website.

## 1. HTML Structure

Use the following HTML structure for the project grid and cards.

```html
<section id="portfolio">
    <h2 style="font-size: 32px; color: #333333; text-align: center; margin-bottom: 60px;">Featured Projects</h2>
    
    <div class="projects-grid">
        <!-- Project 1: StreamFlow Logistics -->
        <div class="project-card">
            <img src="Images/streamflow-workflow.png" alt="StreamFlow Logistics Workflow Optimization" class="project-thumb">
            <h3 class="project-title">StreamFlow Logistics</h3>
            <p class="project-excerpt">
                Workflow optimization that reduced order processing time by 60% through automated inventory tracking, shipping integration, and customer notifications.
            </p>
            <a href="#" class="project-btn">View Project</a>
        </div>

        <!-- Project 2: GreenLeaf Wellness -->
        <div class="project-card">
            <img src="Images/greenleaf-integration.png" alt="GreenLeaf Wellness Digital Integration" class="project-thumb">
            <h3 class="project-title">GreenLeaf Wellness</h3>
            <p class="project-excerpt">
                Integrated CRM, scheduling software, and payment gateway to create a unified client management system with automated appointment reminders.
            </p>
            <a href="#" class="project-btn">View Project</a>
        </div>

        <!-- Project 3: Vantage Point Advisory -->
        <div class="project-card">
            <img src="Images/vantage-growth.png" alt="Vantage Point Advisory Growth System" class="project-thumb">
            <h3 class="project-title">Vantage Point Advisory</h3>
            <p class="project-excerpt">
                Designed repeatable client onboarding process with automated touchpoints, reducing onboarding time by 40% and improving client satisfaction scores.
            </p>
            <a href="#" class="project-btn">View Project</a>
        </div>
    </div>
</section>
```

## 2. CSS Styling

Add the following CSS to your stylesheet to style the grid and cards.

```css
/* Project Grid Styles */
.projects-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 36px;
    align-items: start;
    max-width: 1000px;
    margin: 0 auto;
}

/* Individual Card Container */
.project-card {
    display: flex;
    flex-direction: column;
    gap: 8px;
    padding: 12px;
    border: 1px solid #e0e0e0;
    border-radius: 6px;
    text-align: left;
    background-color: #ffffff;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
    transform: scale(1.02);
    box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

/* Thumbnail Image */
.project-thumb {
    width: 100%;
    height: auto;
    border-radius: 8px;
    display: block;
}

/* Typography */
.project-title {
    font-weight: 600;
    font-size: 16px;
    margin-top: 10px;
    color: #1a1a1a;
}

.project-excerpt {
    max-width: 46ch;
    font-family: 'Merriweather', serif;
    font-size: 13px;
    margin-top: 5px;
    line-height: 1.5;
}

/* Project Card Button */
.project-btn {
    display: inline-block;
    margin-top: 15px;
    padding: 8px 16px;
    font-family: 'Satoshi', sans-serif;
    font-size: 13px;
    font-weight: 600;
    color: #008080;
    background-color: transparent;
    border: 2px solid #008080;
    border-radius: 4px;
    text-decoration: none;
    transition: all 0.3s ease;
}

.project-btn:hover {
    background-color: #008080;
    color: #ffffff;
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0, 128, 128, 0.2);
}

/* Responsive Adjustments */
@media (max-width: 900px) {
    /* Stack cards on tablet */
    .projects-grid {
        grid-template-columns: 1fr;
        max-width: 500px;
    }
}

@media (max-width: 600px) {
    /* Mobile adjustments */
    .projects-grid {
        gap: 24px;
    }

    .project-card {
        padding: 16px;
    }

    .project-title {
        font-size: 18px;
    }

    .project-excerpt {
        font-size: 14px;
    }
}
```

## 3. Assets Required

Ensure the following images are present in your `Images/` directory:
- `Images/streamflow-workflow.png`
- `Images/greenleaf-integration.png`
- `Images/vantage-growth.png`
