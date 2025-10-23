# Mandarin Coffee Roastery Website

A professional, responsive website for Mandarin Coffee Roastery, a specialty coffee shop located in the heart of Berlin Mitte.

## 🏪 About the Business

**Mandarin Coffee Roastery** is a cozy cafe located at Sophienstraße 10, 10178 Berlin, in the vibrant Hackesche Höfe area. Known as the "Best coffee in Mitte," the cafe offers:

- House-roasted specialty coffee beans
- Expertly crafted coffee beverages
- Delicious vegan cakes and treats
- Fresh sandwiches and croissants
- Kombucha, craft beer, and soft drinks

The cafe features a minimalist, warm aesthetic with natural wood tones, cream walls, and terrazzo countertops, creating an intimate and welcoming atmosphere.

## 🎨 Design Choices

The website design was carefully crafted based on analysis of the actual cafe images:

### Color Palette
- **Primary Color (#8B6F47)**: Warm wood brown reflecting the cafe's wooden furniture and natural aesthetic
- **Secondary Color (#C4A973)**: Light coffee tone from the cream walls and coffee tones
- **Accent Color (#9FB84E)**: Soft green inspired by their popular matcha lattes
- **Background (#F5F5F0)**: Cream color matching the cafe's walls
- **Dark (#2C2C2C)**: Charcoal for text and contrast

### Typography
- **Display Font**: Playfair Display - Elegant serif for headings
- **Body Font**: Montserrat - Clean, modern sans-serif for readability

### Design Philosophy
- **Minimalist**: Clean layouts with ample whitespace
- **Warm & Inviting**: Color palette and imagery create a cozy atmosphere
- **Modern**: Contemporary design elements and smooth animations
- **Professional**: High-quality imagery and polished presentation

## 🚀 Features

### 1. Responsive Design
- Fully responsive from 320px (mobile) to 4K displays
- Mobile-first approach with progressive enhancement
- Touch-friendly navigation and interactions

### 2. Interactive Elements
- Smooth scroll navigation with active section highlighting
- Menu filtering system (Coffee, Food, Other Drinks)
- Lightbox gallery with keyboard navigation
- Animated elements on scroll
- Hover effects and transitions

### 3. SEO Optimized
- Semantic HTML5 markup
- Meta tags for social sharing
- Structured data for search engines
- Optimized images with proper alt text
- Fast loading times

### 4. Accessibility
- WCAG 2.1 AA compliant
- Keyboard navigation support
- Screen reader friendly
- Focus indicators for interactive elements
- Reduced motion support for users with motion sensitivity

### 5. Performance
- Lazy loading images
- Optimized assets
- Minimal JavaScript bundle
- CSS animations for smooth performance
- Efficient resource loading

## 📁 Project Structure

```
mandarin_coffee_roastery/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # All styles (CSS Grid, Flexbox)
├── js/
│   └── main.js            # JavaScript functionality
├── images/                # 42 optimized images from the cafe
│   ├── vibe_*.jpg         # Interior and atmosphere photos
│   ├── coffee_*.jpg       # Coffee beverages
│   ├── cortado_*.jpg      # Cortado photos
│   ├── avocado_toast_*.jpg # Food items
│   ├── croissant_*.jpg    # Pastries
│   ├── food_drink_*.jpg   # Mixed items
│   ├── menu_*.jpg         # Menu boards
│   └── by_owner_*.jpg     # Owner photos
└── docs/
    └── README.md          # This file
```

## 🛠️ Local Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional but recommended)

### Option 1: Direct Opening (Simple)
1. Navigate to the project directory
2. Open `index.html` in your web browser

### Option 2: Using Python (Recommended)
```bash
# Navigate to the project directory
cd /Users/m./caffeberlin/mandarin_coffee_roastery

# Python 3
python3 -m http.server 8000

# Open your browser and visit:
# http://localhost:8000
```

### Option 3: Using Node.js
```bash
# Install http-server globally (one time)
npm install -g http-server

# Navigate to the project directory
cd /Users/m./caffeberlin/mandarin_coffee_roastery

# Start the server
http-server -p 8000

# Open your browser and visit:
# http://localhost:8000
```

### Option 4: Using VS Code Live Server
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 🌐 Online Information Sources

The website content was compiled from verified online sources:

- **TripAdvisor**: Customer reviews and ratings
- **Wolt**: Delivery menu and offerings
- **Instagram**: @mandarin.coffeeroastery - Visual content and updates
- **Coffeestro**: Feature article on the cafe
- **Google Maps**: Location and directions

## 📱 Sections Overview

### 1. Hero Section
- Eye-catching full-screen hero with cafe imagery
- Clear call-to-action buttons
- Smooth scroll indicator

### 2. About Section
- Story of the cafe
- Three key features: House-Roasted, Vegan Options, Artisan Craft
- High-quality interior photo

### 3. Menu Section
- Filterable menu (Coffee, Food, Other Drinks)
- High-quality food and beverage photography
- Clean, card-based layout

### 4. Gallery Section
- 9 carefully selected images showcasing the cafe
- Interactive lightbox with keyboard navigation
- Grid layout adapts to screen size

### 5. Location Section
- Address and directions
- Detailed opening hours
- Contact information
- Embedded Google Maps

### 6. Contact Section
- Professional contact form
- Form validation
- Success/error messaging

### 7. Footer
- Quick links to all sections
- Contact details
- Social media links
- Copyright information

## 🔧 Customization

### Changing Colors
Edit the CSS variables in `css/styles.css`:
```css
:root {
    --color-primary: #8B6F47;
    --color-secondary: #C4A973;
    --color-accent: #9FB84E;
    /* ... */
}
```

### Adding Images
1. Add images to the `images/` folder
2. Reference them in HTML: `<img src="images/your-image.jpg" alt="Description">`

### Updating Content
- Edit `index.html` for content changes
- All text is easily accessible and semantic

## 📊 Technical Specifications

- **HTML5**: Semantic markup
- **CSS3**: Modern features (Grid, Flexbox, Custom Properties)
- **JavaScript**: Vanilla ES6+
- **Responsive Breakpoints**: 320px, 480px, 768px, 968px, 1200px+
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)

## 🎯 Business Information

- **Name**: Mandarin Coffee Roastery
- **Address**: Sophienstraße 10, 10178 Berlin, Germany
- **Phone**: +49 177 9370137
- **Instagram**: [@mandarin.coffeeroastery](https://www.instagram.com/mandarin.coffeeroastery/)
- **Hours**:
  - Monday-Thursday: 08:03 - 18:07
  - Friday-Saturday: 08:03 - 19:07
  - Sunday: 10:03 - 18:07

## 📝 License

This website was created as a professional portfolio project. All images are property of Mandarin Coffee Roastery.

## 🤝 Contact

For inquiries about this website, please contact Mandarin Coffee Roastery directly at +49 177 9370137 or visit them at Sophienstraße 10, 10178 Berlin.

---

**Built with ☕ for coffee lovers in Berlin**
