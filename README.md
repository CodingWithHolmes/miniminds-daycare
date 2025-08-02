# Mini Minds Daycare Center Website

A modern, responsive single-page website for Mini Minds Daycare Center, designed to showcase the facility, programs, and provide easy contact for parents.

## Features

- **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
- **Modern UI**: Clean, family-friendly design with smooth animations
- **Contact Form**: Interactive enrollment inquiry form with validation
- **Gallery Section**: Placeholder for facility and activity photos
- **Testimonials**: Customer reviews section
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Accessibility**: WCAG compliant with proper focus states and semantic HTML

## File Structure

```
/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # Main stylesheet
├── js/
│   └── main.js         # JavaScript functionality
├── images/
│   ├── facility/       # Facility photos
│   ├── activities/     # Activity photos
│   └── icons/          # Icon files
└── README.md           # This file
```

## Setup Instructions

### Local Development

1. Clone or download this repository
2. Open `index.html` in your web browser
3. The website should load immediately with all functionality

### GitHub Pages Deployment

1. Push this repository to your GitHub account
2. Go to repository Settings > Pages
3. Select "Deploy from a branch" and choose `main` branch
4. Your website will be available at `https://yourusername.github.io/repository-name`

## Customization

### Content Updates

- **Business Information**: Update contact details, hours, and address in `index.html`
- **Programs**: Modify age groups and descriptions in the Programs section
- **Testimonials**: Replace with real customer reviews
- **About Section**: Update with your daycare's specific information

### Styling

- **Colors**: Modify the CSS variables in `css/styles.css`:
  - Primary green: `#4a7c59`
  - Dark green: `#2c5530`
  - Accent yellow: `#ffd93d`
- **Fonts**: Change the Google Fonts import in `index.html`
- **Layout**: Adjust grid layouts and spacing in the CSS

### Images

Replace placeholder images in the gallery section:

1. Add your photos to the `images/` directories
2. Update the HTML to use real images:
   ```html
   <img src="images/facility/classroom.jpg" alt="Classroom" loading="lazy">
   ```

### Form Handling

The contact form currently shows a success message. To handle real form submissions:

1. **EmailJS**: Add EmailJS for email functionality
2. **Netlify Forms**: Deploy to Netlify for built-in form handling
3. **Custom Backend**: Integrate with your own backend service

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized images (max 500KB each recommended)
- Minimal JavaScript bundle
- Fast loading times
- Lazy loading for images
- Smooth animations with reduced motion support

## Accessibility Features

- Semantic HTML structure
- Proper heading hierarchy
- Alt text for images
- Focus indicators
- Keyboard navigation support
- Screen reader friendly
- Reduced motion support

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For questions or customization help, please contact the development team.

---

**Mini Minds Daycare Center** - Nurturing young minds and building bright futures. 🏫👶 