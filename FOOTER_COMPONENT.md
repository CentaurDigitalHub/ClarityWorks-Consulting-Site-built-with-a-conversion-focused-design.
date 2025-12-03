# Footer Component Instructions

These instructions detail how to build and style the site footer used in the ClarityWorks Consulting website.

## 1. HTML Structure

Use the following HTML structure for the footer.

```html
<footer class="site-footer">
    <div class="footer-links">
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
        <a href="terms.html">Terms</a>
        <a href="privacy.html">Privacy</a>
    </div>

    <div class="footer-social">
        <!-- Facebook -->
        <a href="https://www.facebook.com" aria-label="Facebook" target="_blank" rel="noopener noreferrer">
            <svg class="icon" width="24" height="24" viewBox="0 0 24 24" fill="currentColor"
                xmlns="http://www.w3.org/2000/svg">
                <path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"></path>
            </svg>
        </a>
        <!-- Instagram -->
        <a href="https://www.instagram.com" aria-label="Instagram" target="_blank" rel="noopener noreferrer">
            <svg class="icon" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                stroke-width="2" stroke-linecap="round" stroke-linejoin="round" xmlns="http://www.w3.org/2000/svg">
                <rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
                <path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"></path>
                <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
            </svg>
        </a>
        <!-- X (formerly Twitter) -->
        <a href="https://twitter.com" aria-label="X (formerly Twitter)" target="_blank" rel="noopener noreferrer">
            <svg class="icon" width="24" height="24" viewBox="0 0 24 24" fill="currentColor"
                xmlns="http://www.w3.org/2000/svg">
                <path
                    d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z">
                </path>
            </svg>
        </a>
        <!-- LinkedIn -->
        <a href="https://www.linkedin.com" aria-label="LinkedIn" target="_blank" rel="noopener noreferrer">
            <svg class="icon" width="24" height="24" viewBox="0 0 24 24" fill="currentColor"
                xmlns="http://www.w3.org/2000/svg">
                <path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2z">
                </path>
                <circle cx="4" cy="4" r="2"></circle>
            </svg>
        </a>
    </div>

    <p class="footer-copy">© 2025 ClarityWorks Consulting. All rights reserved.</p>
</footer>
```

## 2. CSS Styling

Add the following CSS to your stylesheet to style the footer.

```css
/* Footer Container */
.site-footer {
    background-color: #008080;
    color: #ffffff;
    padding: 60px 20px;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 30px;
}

/* Footer Links (About, Services, etc.) */
.footer-links {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
}

.footer-links a {
    color: #ffffff;
    text-decoration: none;
    font-weight: 500;
    font-size: 16px;
    transition: opacity 0.3s ease;
}

.footer-links a:hover {
    opacity: 0.8;
}

/* Social Icons */
.footer-social {
    display: flex;
    gap: 20px;
}

.footer-social a {
    color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    background-color: rgba(255, 255, 255, 0.1);
    transition: all 0.3s ease;
}

.footer-social a:hover {
    background-color: #ffffff;
    color: #008080;
    transform: translateY(-3px);
}

.footer-social .icon {
    width: 20px;
    height: 20px;
    fill: currentColor;
}

/* Specific fix for icons using stroke (e.g., Instagram) */
.footer-social .icon[stroke] {
    stroke: currentColor;
    fill: none;
}

/* Copyright Text */
.footer-copy {
    font-size: 14px;
    color: rgba(255, 255, 255, 0.7);
    margin-top: 10px;
}

/* Responsive Adjustments */
@media (max-width: 600px) {
    .footer-links {
        flex-direction: column;
        gap: 15px;
    }
}
```
