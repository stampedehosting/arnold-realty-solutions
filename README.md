# Arnold Realty Solutions - Single Page Website

## Overview
This is a fully responsive, single-page website for Arnold Realty Solutions, a cash home buying company. The website features a video pre-loader, mobile-responsive design, and all code is contained in a single HTML file with inline CSS and JavaScript.

## Features

### 1. Video Pre-loader
- **Desktop**: Displays at 1920x1080 resolution with letterboxing
- **Mobile**: Full-screen video that covers the entire viewport
- **Media Query**: Automatically switches between mobile and desktop layouts
- **Skip Button**: Users can skip the intro video at any time
- **Auto-hide**: Video automatically disappears after playback or after 5 seconds

### 2. Mobile Responsive Design
- Fully responsive layout that adapts to all screen sizes
- Mobile-friendly navigation with hamburger menu
- Touch-optimized buttons and forms
- Optimized images and content for mobile devices

### 3. Sections Included
1. **Hero Section**: Eye-catching header with lead capture form
2. **About Section**: Company information and mission statement
3. **Services Section**: Four key services with images
4. **Process Section**: 4-step process explanation
5. **Gallery Section**: Showcase of work and community impact
6. **Testimonials Section**: Customer success stories
7. **CTA Section**: Call-to-action with contact buttons
8. **Footer**: Navigation links and copyright information

### 4. Interactive Features
- Smooth scrolling navigation
- Animated sections on scroll
- Form validation and submission handling
- Mobile menu toggle
- Hover effects on cards and buttons
- Sticky navigation bar

## Eight Custom PNG Images

All images are located in the `/images/` folder:

1. **cash_home_buying.png** - Aerial neighborhood view with cash and keys overlay
2. **simple_process.png** - 4-step process infographic
3. **community_revitalization.png** - Beautiful aerial view of revitalized neighborhood
4. **no_repairs_needed.png** - House "as-is" concept with no repairs symbol
5. **fast_closing.png** - Calendar with quick closing timeline
6. **avoid_foreclosure.png** - Relieved homeowner celebrating freedom
7. **faith_integrity.png** - Professional handshake with house and cross
8. **customer_success.png** - Happy family with SOLD sign

## Technical Specifications

### HTML
- Single HTML file with all code inline
- Semantic HTML5 elements
- Accessible form elements with proper labels
- Meta viewport tag for mobile responsiveness

### CSS
- Inline CSS within `<style>` tags
- Mobile-first responsive design
- Flexbox and CSS Grid for layouts
- Media queries for mobile (< 768px) and desktop (≥ 768px)
- Smooth transitions and animations
- Custom color scheme matching the original website

### JavaScript
- Inline JavaScript within `<script>` tags
- Video preloader control
- Mobile menu toggle
- Form submission handling
- Smooth scroll navigation
- Intersection Observer for scroll animations
- Navbar scroll effects

### Color Scheme
- **Primary**: #1a5f7a (Teal/Navy Blue)
- **Secondary**: #f4a261 (Gold/Orange)
- **Accent**: #2a9d8f (Teal Green)
- **Background**: #f8f9fa (Light Gray)
- **Text**: #333 (Dark Gray)
- **White**: #fff

## Browser Compatibility
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Usage Instructions

### To View the Website:
1. Open `index.html` in any modern web browser
2. The video preloader will play automatically
3. Click "Skip Intro" to bypass the video
4. Navigate using the menu or scroll down

### To Customize:
1. **Change Colors**: Edit the CSS color values in the `<style>` section
2. **Update Content**: Modify the HTML text within each section
3. **Replace Images**: Replace the image files in the `/images/` folder
4. **Change Video**: Update the video source URL in the `<video>` tag
5. **Add Phone Number**: Replace `+1234567890` in the "Call Us Now" button

### To Deploy:
1. Upload the `index.html` file and `/images/` folder to your web server
2. Ensure all image paths are correct
3. Test on mobile and desktop devices
4. Configure form submission to connect to your backend or email service

## Form Integration
The form currently displays an alert message on submission. To integrate with a real backend:

1. **Email Service**: Use a service like Formspree, EmailJS, or SendGrid
2. **CRM Integration**: Connect to HubSpot, Salesforce, or similar
3. **Custom Backend**: Send form data to your own API endpoint

Example with Formspree:
```javascript
function handleFormSubmit(event) {
    event.preventDefault();
    const form = event.target;
    const data = new FormData(form);
    
    fetch('https://formspree.io/f/YOUR_FORM_ID', {
        method: 'POST',
        body: data,
        headers: {
            'Accept': 'application/json'
        }
    }).then(response => {
        if (response.ok) {
            alert('Thank you! We will contact you shortly.');
            form.reset();
        }
    });
}
```

## Video Pre-loader Details

### Desktop (≥ 768px):
- Max width: 1920px
- Max height: 1080px
- Object-fit: contain (letterboxing)
- Centered on screen

### Mobile (< 768px):
- Width: 100vw
- Height: 100vh
- Object-fit: cover (full screen)
- No letterboxing

### Video Source
The website uses a free stock video from Pixabay. You can replace this with your own video by updating the `<source>` tag:

```html
<source src="YOUR_VIDEO_URL.mp4" type="video/mp4">
```

**Recommended Video Specifications:**
- Format: MP4 (H.264 codec)
- Resolution: 1920x1080 (Full HD)
- Duration: 5-10 seconds
- File size: < 5MB for fast loading
- Content: Aerial neighborhood footage or real estate imagery

## Performance Optimization

### Current Optimizations:
- Inline CSS and JavaScript (no external files)
- Lazy loading for images (browser native)
- Optimized video loading with `playsinline` attribute
- Minimal JavaScript for fast execution
- CSS transitions instead of JavaScript animations

### Further Optimizations:
1. Compress images to WebP format
2. Use a CDN for video hosting
3. Implement lazy loading for below-the-fold images
4. Minify HTML, CSS, and JavaScript for production
5. Add caching headers on the server

## Accessibility Features
- Semantic HTML structure
- Alt text for all images
- Keyboard navigation support
- Focus states for interactive elements
- Sufficient color contrast
- Responsive text sizing

## SEO Considerations
- Descriptive page title
- Meta description (add in `<head>`)
- Semantic heading hierarchy (H1, H2, H3)
- Alt text for images
- Clean URL structure
- Mobile-friendly design

## Support and Maintenance
For questions or issues with this website, please contact the development team.

## License
This website is created for Arnold Realty Solutions. All rights reserved.

---

**Created**: 2025
**Version**: 1.0
**Technology**: HTML5, CSS3, JavaScript (ES6)
