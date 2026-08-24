# Art Portfolio Website

An interactive art portfolio website with smooth scrolling animations and visual effects.

## Features

- **First Page**: All black background with a welcome title and scrolling paint brush/colored pencil image
- **Second Page**: Moving paint brush and colored pencil animations that move upward in a continuous loop
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Smooth Animations**: CSS animations with parallax effects for engaging user experience
- **Keyboard Navigation**: Use arrow keys to navigate between pages

## Project Structure

```
.
├── index.html      # Main HTML file
├── styles.css      # CSS styling and animations
├── script.js       # JavaScript for interactivity
├── assets/         # Image folder (create this folder)
│   ├── paint-brush-pencils.png
│   ├── paint-brush.png
│   └── colored-pencil.png
└── README.md       # This file
```

## Setup Instructions

1. **Create an assets folder** in the root directory:
   ```bash
   mkdir assets
   ```

2. **Add your images** to the assets folder:
   - `paint-brush-pencils.png` - A combined image of paint brushes and colored pencils for the first page
   - `paint-brush.png` - A paint brush image for the animation
   - `colored-pencil.png` - A colored pencil image for the animation

3. **Open index.html** in your web browser to view the portfolio

## Image Specifications

### paint-brush-pencils.png
- Recommended size: 800x600px or larger
- Format: PNG with transparency or JPEG
- Content: Combined image of various paint brushes and colored pencils

### paint-brush.png & colored-pencil.png
- Recommended size: 400x400px or larger
- Format: PNG with transparency works best
- Content: Individual, centered images of a paint brush and colored pencil

## Customization

### Colors
Edit the color values in `styles.css`:
- Background color: Change `#000000` values
- Text color: Change `#ffffff` and `#e0e0e0` values
- Gradient: Modify the gradient in `.page-2`

### Animation Speed
Modify the animation duration in `styles.css`:
- Change `4s` in `moveUp` animation to increase/decrease speed
- Change `3s` in `float` animation for first page effect

### Element Sizes
Adjust in `styles.css`:
- `.moving-element`: Width and height values
- `.hero-image`: `max-width` and `max-height` values

## Browser Compatibility

- Chrome/Edge: Full support
- Firefox: Full support
- Safari: Full support
- Mobile browsers: Full support with responsive design

## Tips for Best Results

1. Use high-quality images for best visual effect
2. Ensure images have transparent backgrounds for better integration
3. Test on different screen sizes to ensure responsive behavior
4. Optimize images for web to ensure fast loading

Enjoy your art portfolio! 🎨
