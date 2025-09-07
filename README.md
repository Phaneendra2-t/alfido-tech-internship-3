# Random Color Generator

A beautiful, interactive web application that generates random colors with a modern, animated interface. Built with vanilla HTML, CSS, and JavaScript to demonstrate event handling and DOM manipulation.

## 🎨 Features

- **Random Color Generation**: Click the button to generate beautiful random colors
- **Dynamic Background**: Background changes with smooth gradient transitions
- **Color History**: View and reuse your last 8 generated colors
- **Copy to Clipboard**: Copy hex color codes with one click
- **Reset Functionality**: Return to the original color scheme
- **Keyboard Shortcuts**: 
  - `Space` - Generate new color
  - `Ctrl + R` - Reset to original color
- **Responsive Design**: Works perfectly on desktop and mobile devices
- **Interactive Animations**: Hover effects, loading states, and smooth transitions
- **3D Tilt Effect**: Container tilts based on mouse movement for added interactivity

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required!

### Installation

1. Clone or download this repository
2. Open `task3.html` in your web browser
3. Start generating random colors!

## 🎯 How to Use

1. **Generate Colors**: Click the "Change Color" button to generate a new random color
2. **View Current Color**: The current hex color code is displayed below the button
3. **Copy Colors**: Click "Copy Color" to copy the current hex code to your clipboard
4. **Reset**: Click "Reset" to return to the original color scheme
5. **Browse History**: Click on any color in the "Recent Colors" section to apply it
6. **Keyboard Shortcuts**: Use Space to generate colors or Ctrl+R to reset

## 🛠️ Technical Details

### Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: 
  - CSS Grid and Flexbox for layout
  - CSS Custom Properties (variables)
  - Advanced animations and transitions
  - Backdrop filters and glassmorphism effects
  - Responsive design with media queries
- **Vanilla JavaScript**:
  - ES6+ features (classes, arrow functions, async/await)
  - DOM manipulation and event handling
  - Color manipulation algorithms
  - Clipboard API integration

### Key Features Implementation

- **Color Generation**: Random RGB values converted to hex format
- **Gradient Creation**: Dynamic gradient backgrounds with color variations
- **History Management**: Array-based color history with click-to-apply functionality
- **Animation System**: CSS keyframes and JavaScript-triggered animations
- **Responsive Design**: Mobile-first approach with flexible layouts

## 🎨 Color System

The application uses a sophisticated color system:

- **Primary Colors**: CSS custom properties for consistent theming
- **Gradient Variations**: Multiple gradient directions for visual variety
- **Color Manipulation**: Functions to lighten and darken colors for gradients
- **Accessibility**: High contrast text and readable color combinations

## 📱 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

## 🔧 Customization

You can easily customize the application by modifying:

- **Colors**: Update CSS custom properties in the `:root` selector
- **Animation Speed**: Adjust transition durations in CSS
- **History Limit**: Change `maxHistory` value in the JavaScript class
- **Gradient Styles**: Modify the gradient arrays in `changeBackgroundColor()`

## 📄 File Structure

```
alfido-3/
├── task3.html          # Main application file
└── README.md          # This documentation
```

## 🎯 Learning Objectives

This project demonstrates:

- **Event Handling**: Click events, keyboard events, and mouse interactions
- **DOM Manipulation**: Creating, updating, and styling elements dynamically
- **CSS Animations**: Keyframes, transitions, and transform effects
- **JavaScript Classes**: Object-oriented programming with ES6 classes
- **Color Theory**: RGB to hex conversion and color manipulation
- **Responsive Design**: Mobile-first CSS and flexible layouts
- **Modern Web APIs**: Clipboard API and async/await patterns

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🎉 Acknowledgments

- Font Awesome for the beautiful icons
- Google Fonts for the Poppins font family
- Modern CSS techniques for the glassmorphism effects

---

**Enjoy generating beautiful random colors!** 🎨✨
