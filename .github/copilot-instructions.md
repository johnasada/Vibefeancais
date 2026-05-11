<!-- Use this file to provide workspace-specific custom instructions to Copilot. For more details, visit https://code.visualstudio.com/docs/copilot/copilot-customization#_use-a-githubcopilotinstructionsmd-file -->

# Vibe Francais Website Project Instructions

This workspace contains the website for **Vibe Francais**, a French language school and translation service provider.

## Project Overview

- **Project Type:** Static Website (HTML/CSS/JavaScript)
- **Purpose:** Professional website showcasing French language programs, pricing, and services
- **Color Scheme:** French flag colors (Blue dominant, White, Red)
- **Responsive Design:** Mobile-first approach

## File Structure

```
├── index.html              # Main website page
├── css/style.css          # All styling with CSS variables
├── js/script.js           # Interactivity and animations
├── assets/                # Images and media files (to be added)
├── README.md              # Project documentation
└── .github/               # GitHub configuration
    └── copilot-instructions.md  # This file
```

## Key Features

- Responsive navigation with hamburger menu
- 6 program offerings with detailed descriptions
- Comprehensive pricing information
- Class schedule display
- Contact form with validation
- Smooth animations and transitions
- Mobile-optimized layout
- Back-to-top button
- Intersection observer for lazy animations

## Development Guidelines

### Adding Content
- Update program descriptions in `index.html` section
- Modify pricing directly in the pricing cards section
- Change schedule information in the schedule grid
- Update contact form fields as needed

### Styling
- Use CSS variables defined in `:root` of `style.css`
- Maintain consistency with French flag color scheme
- Keep responsive breakpoints for mobile (768px) and small screens (480px)
- Use flexbox and grid for layouts

### JavaScript
- Mobile menu toggle in hamburger functionality
- Form validation for contact form
- Smooth scrolling for navigation links
- Intersection observer for scroll animations
- Active link highlighting on scroll

## Common Tasks

### To add a new program:
1. Add a new `.program-card` div in `index.html`
2. Include program header with h3, subtitle, details list, and features
3. Style automatically inherits from `.program-card` CSS class

### To add an image:
1. Place image in `assets/` folder
2. Add `<img>` tag in `index.html`
3. Use `loading="lazy"` attribute for performance

### To modify colors:
1. Edit CSS variables in `css/style.css` `:root` section
2. All colors are centralized for easy updates
3. Primary colors: --primary-blue, --primary-white, --primary-red

### To update pricing:
1. Modify the `.price-option` elements in the pricing section
2. Update price text in `.price` class
3. Pricing cards automatically adapt to content

## Testing Considerations

- Test on multiple devices and screen sizes
- Verify form validation works correctly
- Check all navigation links scroll smoothly
- Ensure mobile menu opens/closes properly
- Validate accessibility (keyboard navigation, color contrast)
- Test contact form submission

## Performance Notes

- No external dependencies or build process required
- All CSS is inline (single file)
- JavaScript is vanilla (no frameworks)
- Images use lazy loading when added
- Smooth animations use CSS transitions for performance

## Future Enhancement Ideas

- Add student testimonials section
- Integrate with email service for form submissions
- Create teacher/staff profiles
- Add FAQ section
- Implement class enrollment system
- Add blog for learning tips
- Create resource download library
- Add WhatsApp/Telegram contact buttons

## Maintenance

- Keep content updated with current program information
- Review pricing regularly (currently in Naira ₦)
- Update schedule as class times change
- Monitor form submissions and respond promptly
- Test website regularly across browsers

---

**Last Updated:** April 2026
**Maintained by:** Vibe Francais Team
