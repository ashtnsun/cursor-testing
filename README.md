# Purdue University Website Prototype

A high-fidelity prototype website for Purdue University, converted from wireframe designs into a fully functional, responsive web application.

## Features

### 🎨 Modern Design
- Clean, professional UI with Purdue's brand colors (#c41e3a)
- Responsive design that works on desktop, tablet, and mobile
- Smooth animations and hover effects
- Accessible navigation and keyboard support

### 📱 Responsive Layout
- Mobile-first design approach
- Flexible grid layouts that adapt to screen size
- Touch-friendly navigation for mobile devices
- Optimized typography and spacing

### 🚀 Interactive Elements
- Smooth scrolling navigation
- Interactive buttons with ripple effects
- Search functionality
- Carousel navigation for campus exploration
- Hover effects and transitions

## Pages

### 1. Home Page (`index.html`)
- Hero section with call-to-action
- "Take Your Step" search section
- Campus exploration carousel
- News section with featured articles
- Responsive content grid

### 2. Life at Purdue (`life-at-purdue.html`)
- Student body showcase
- Athletics section with news updates
- Housing information and portal links
- Activities and organizations
- Religious life information

### 3. Explore Campus (`explore-campus.html`)
- Campus overview and description
- Multiple Purdue Mall sections
- Interactive campus navigation
- Detailed campus information
- Visual campus grid

## Technical Implementation

### HTML5 Structure
- Semantic HTML elements for accessibility
- Proper heading hierarchy
- ARIA labels and roles where needed
- Clean, maintainable code structure

### CSS3 Styling
- Modern CSS Grid and Flexbox layouts
- CSS custom properties for consistent theming
- Smooth transitions and animations
- Mobile-first responsive design
- Cross-browser compatibility

### JavaScript Functionality
- Vanilla JavaScript (no dependencies)
- Smooth scrolling navigation
- Interactive carousel controls
- Search functionality
- Accessibility features
- Performance optimizations

## Getting Started

1. **Clone or download** the project files
2. **Open** `index.html` in a web browser
3. **Navigate** between pages using the main navigation
4. **Test** responsive design by resizing the browser window

### Local Development Server
```bash
# Start a local server (Python 3)
python3 -m http.server 8000

# Or using Node.js
npx serve .

# Or using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Browser Support

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## File Structure

```
/
├── index.html              # Home page
├── life-at-purdue.html     # Life at Purdue page
├── explore-campus.html     # Explore Campus page
├── styles.css             # Main stylesheet
├── script.js              # JavaScript functionality
└── README.md              # This file
```

## Design Principles

### User Experience
- Intuitive navigation and information architecture
- Clear visual hierarchy and typography
- Consistent interaction patterns
- Fast loading and smooth performance

### Accessibility
- Keyboard navigation support
- Screen reader compatibility
- High contrast ratios
- Focus management
- Semantic HTML structure

### Performance
- Optimized CSS and JavaScript
- Minimal external dependencies
- Efficient animations and transitions
- Mobile-optimized loading

## Customization

### Colors
The website uses Purdue's official colors:
- Primary: #c41e3a (Purdue Red)
- Secondary: #8b0000 (Dark Red)
- Neutral: #333, #666, #999

### Typography
- Font Family: Inter (Google Fonts)
- Weights: 300, 400, 500, 600, 700, 800
- Responsive font sizing

### Layout
- Container max-width: 1200px
- Mobile breakpoints: 768px, 480px
- Grid gaps and spacing: 20px, 30px, 40px

## Future Enhancements

- [ ] Add real content and images
- [ ] Implement backend search functionality
- [ ] Add user authentication
- [ ] Create admin dashboard
- [ ] Add analytics tracking
- [ ] Implement progressive web app features

## Credits

- **Design**: Based on wireframe designs by Ashton Sun - UXD Learning Studio
- **Development**: High-fidelity prototype implementation
- **Icons**: Font Awesome 6.0
- **Fonts**: Google Fonts (Inter)

---

*This is a prototype website created for educational and demonstration purposes.*