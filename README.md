Product Preview Card Component
A responsive product card component built with HTML and CSS, showcasing a perfume product with clean design and mobile-first approach.
📱 Preview
Mobile Design (343px)

Vertical layout with image stacked on top
Full-width card with rounded corners
Optimized for touch interactions

Desktop Design (600px+)

Horizontal two-column layout
Image takes full height on the left
Content optimized for larger screens

🚀 Features

Responsive Design: Mobile-first approach with seamless desktop adaptation
Modern CSS: Uses CSS Grid, Flexbox, and modern properties like aspect-ratio
Accessibility: Proper semantic HTML and ARIA labels
Interactive Elements: Hover effects on buttons with smooth transitions
Optimized Typography: Custom Google Fonts (Montserrat + Fraunces)
Clean Code: Well-structured and commented CSS

🛠️ Technologies Used

HTML5: Semantic markup
CSS3: Modern styling with Grid and Flexbox
Google Fonts: Montserrat and Fraunces font families
SVG Icons: Scalable cart icon for button

📂 Project Structure
project-folder/
├── index.html          # Main HTML file
├── style.css           # CSS styles
├── images/
│   ├── product-image-mobile.jpg
│   ├── product-image-desktop.jpg
│   └── icon-cart.svg
└── README.md           # Project documentation
🎨 Design Specifications
Colors

Primary Green: #3d8168
Dark Green (Hover): #1a4032
Background: #f2ebe3
Dark Text: #1c232b
Secondary Text: #6c7289
White: #ffffff

Typography

Headings: Fraunces (700 weight)
Body Text: Montserrat (500, 700 weights)
Mobile Font Sizes: 14px-32px
Desktop Font Sizes: Optimized for readability

Breakpoints

Mobile: Default (up to 599px)
Desktop: 600px and above

📱 Mobile-First Approach
The design follows mobile-first principles:

Base styles target mobile devices
Media queries enhance for desktop
Touch-friendly button sizing (48px minimum)
Accessible font sizes (16px+ to prevent zoom)

🔧 Key CSS Techniques
Responsive Image Handling
css/* Mobile: Square aspect ratio */
.product-image {
    aspect-ratio: 1 / 1;
    object-fit: cover;
}

/* Desktop: Full height */
@media (min-width: 600px) {
    .product-image {
        height: 100%;
        aspect-ratio: unset;
    }
}
Flexible Grid Layout
css@media (min-width: 600px) {
    .product-card {
        display: grid;
        grid-template-columns: 1fr 1fr;
    }
}
Modern Button Design
css.add-to-cart-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
    min-height: 48px; /* Touch-friendly */
}
🚀 Getting Started

Clone or download the project files
Open index.html in your browser
Resize the window to see responsive behavior
Test on mobile devices for touch interactions

📝 Best Practices Implemented

✅ Mobile-first responsive design
✅ Semantic HTML structure
✅ Accessible color contrast
✅ Touch-friendly interactive elements
✅ Clean, maintainable CSS
✅ Modern CSS properties
✅ Cross-browser compatibility

🎯 Learning Outcomes
This project demonstrates:

CSS Grid vs Flexbox usage
Mobile-first responsive design
Modern CSS properties (aspect-ratio, object-fit)
Typography pairing and hierarchy
Interactive state design
Performance optimization

🌐 Browser Support

Modern browsers: Chrome, Firefox, Safari, Edge
Mobile browsers: iOS Safari, Chrome Mobile
CSS Grid support: IE11+ (with fallbacks)

📈 Performance Notes

Inline SVG: Reduces HTTP requests
Google Fonts: Optimized loading with preconnect
Efficient CSS: No unused styles
Responsive images: Proper object-fit usage

🤝 Contributing
Feel free to fork this project and submit improvements:

Fork the repository
Create a feature branch
Make your changes
Test responsiveness
Submit a pull request

📄 License
This project is open source and available under the MIT License.
🏆 Credits

Design Challenge: Frontend Mentor
Fonts: Google Fonts (Montserrat, Fraunces)
Icons: Custom SVG cart icon
