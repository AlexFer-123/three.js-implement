# 🌐 Liquid Sphere - Interactive 3D Experience

A modern, interactive 3D sphere application built with Three.js featuring liquid design aesthetics, mouse-controlled movement, and advanced visual effects.

![Liquid Sphere Demo](https://img.shields.io/badge/Demo-Live-brightgreen)
![Three.js](https://img.shields.io/badge/Three.js-r128-blue)
![HTML5](https://img.shields.io/badge/HTML5-CSS3-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)

## ✨ Features

### 🎨 **Modern Liquid Design**
- **Fluid background shapes** with organic floating animations
- **Glassmorphism UI panels** with backdrop blur effects
- **Radial gradients** with vibrant blue/purple color scheme
- **Modern typography** using Google Fonts (Inter)
- **Standardized 8px border-radius** across all elements

### 🖱️ **Mouse Interaction**
- **Real-time sphere movement** following mouse position
- **Smooth interpolation** for natural motion
- **Adjustable sensitivity** control
- **Live mouse position indicator**
- **Custom cursor** with blend mode effects

### 🎪 **Advanced UI/UX**
- **Custom cursor** with scale effects on interaction
- **Glass panels** with backdrop blur and transparency
- **Hover animations** on all interactive elements
- **Modern sliders** with gradient thumbs
- **Responsive layout** adapting to window size
- **Floating particles** for ambient effects

### ⚡ **3D Visual Effects**
- **High-quality sphere geometry** (64 segments)
- **PBR material** with metalness and roughness
- **Dynamic lighting system** with multiple light sources
- **3D particle system** with color variations
- **Breathing effect** on the sphere
- **Fog/atmosphere** for depth perception
- **Real-time shadows** with soft shadow mapping

### 🎛️ **Interactive Controls**
- ⏸️ **Play/Pause animation** toggle
- 🎨 **Color cycling** through 12 beautiful colors
- 🔄 **Reset position** to center
- **Speed control** for rotation animation
- **Size adjustment** with breathing effect
- **Mouse sensitivity** configuration

## 🚀 Getting Started

### Prerequisites
- Modern web browser with WebGL support
- No additional installations required (uses CDN)

### Installation
1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start interacting with the sphere!

```bash
git clone <repository-url>
cd three.js
open index.html
```

## 🛠️ Technical Implementation

### Architecture
```
index.html
├── CSS Styling (Liquid Design + Glassmorphism)
├── HTML Structure (Semantic Layout)
└── JavaScript (Three.js Integration)
    ├── Scene Setup
    ├── Geometry & Materials
    ├── Lighting System
    ├── Particle Effects
    ├── Mouse Interaction
    └── Animation Loop
```

### Key Technologies
- **Three.js r128** - 3D graphics library
- **WebGL** - Hardware-accelerated 3D rendering
- **CSS3** - Modern styling with backdrop-filter
- **HTML5** - Semantic structure
- **JavaScript ES6+** - Modern language features

## 📋 Detailed Features

### 🎨 Visual Design
- **Liquid background shapes**: Animated organic forms with CSS transforms
- **Glassmorphism panels**: Semi-transparent panels with backdrop blur
- **Color palette**: Carefully selected gradient colors for modern aesthetics
- **Typography**: Inter font family for clean, modern text
- **Consistent spacing**: 8px border-radius standardization

### 🖱️ Mouse Controls
- **Position tracking**: Real-time mouse position normalization (-1 to 1)
- **Smooth interpolation**: Linear interpolation (lerp) for fluid movement
- **Sensitivity control**: User-adjustable mouse responsiveness
- **Visual feedback**: Live coordinate display

### 🌟 3D Graphics
- **Sphere geometry**: High-resolution sphere (64x64 segments)
- **PBR material**: Physically Based Rendering with metalness/roughness
- **Multi-light setup**: Ambient, directional, and point lights
- **Shadow mapping**: Real-time soft shadows (4K resolution)
- **Post-processing**: Tone mapping and color encoding

### 🎭 Animation System
- **Automatic rotation**: Smooth multi-axis rotation
- **Breathing effect**: Sine wave-based scaling animation
- **Particle motion**: 3D particle system with rotation
- **Color transitions**: Smooth material color changes
- **Performance optimization**: RequestAnimationFrame for 60fps

### 🎛️ User Interface
- **Modular controls**: Organized control groups
- **Real-time feedback**: Instant visual response to changes
- **Accessibility**: Keyboard-friendly controls
- **Responsive design**: Adapts to different screen sizes

## 🎨 Color Palette

The application uses a carefully curated set of 12 colors:

```javascript
const colors = [
    0x667eea, // Blue Purple
    0x764ba2, // Deep Purple
    0xf093fb, // Pink Purple
    0xf5576c, // Coral Red
    0x4facfe, // Sky Blue
    0x00f2fe, // Cyan
    0x43e97b, // Green
    0x38f9d7, // Turquoise
    0xffecd2, // Cream
    0xfcb69f, // Peach
    0xa8edea, // Light Cyan
    0xfed6e3  // Light Pink
];
```

## 🔧 Customization

### Adjusting Mouse Sensitivity
```javascript
let mouseSensitivity = 0.8; // Default value
// Range: 0.1 to 2.0
```

### Modifying Animation Speed
```javascript
let animationSpeed = 1; // Default value
// Range: 0 to 3.0
```

### Changing Sphere Size
```javascript
// Size is controlled via slider
// Range: 0.5 to 2.5 scale factor
```

### Adding New Colors
```javascript
// Add hex colors to the colors array
const colors = [
    // ... existing colors
    0xYOURCOLOR // Add your custom color
];
```

## 📱 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ⚠️ Internet Explorer (Not supported)

## 🎯 Performance Considerations

- **High-performance renderer**: Optimized WebGL settings
- **Efficient geometry**: Reused sphere geometry
- **Shadow optimization**: Controlled shadow map resolution
- **Particle management**: Limited particle count for performance
- **Animation optimization**: RequestAnimationFrame for smooth 60fps

## 🔮 Future Enhancements

- [ ] VR/AR support
- [ ] Audio-reactive features
- [ ] Texture mapping options
- [ ] Export/share functionality
- [ ] Mobile touch controls
- [ ] Preset configurations
- [ ] Performance analytics

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

If you have any questions or need help, please open an issue on GitHub.

---

**Made with ❤️ using Three.js and modern web technologies**
