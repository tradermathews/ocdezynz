# OC DEZYNZ — Premium Graphics, Design & Videography

A high-end portfolio website for OC DEZYNZ, a luxury creative studio specializing in brand graphics, design strategy, and cinematic videography.

## 🎨 Features

- **Hero Section**: Animated gradient branding with scroll indicator
- **Services**: Premium card UI with icon badges and feature lists
- **Portfolio**: Dynamic masonry grid with 6+ projects, smooth hover overlays and category badges
- **About**: Studio positioning with key stats
- **Contact**: Fully functional form with direct mailto/tel links
- **Responsive Design**: Mobile-first, optimized for all devices
- **Micro-interactions**: Smooth animations, glass morphism, and sophisticated shadows
- **Accessibility**: Focus states, semantic HTML, keyboard navigation

## 🛠️ Tech Stack

- **HTML5**: Semantic structure
- **CSS3**: Advanced layout (Grid, Flexbox), animations, backdrop-filter
- **JavaScript**: Smooth scroll navigation, form handling, Intersection Observer for scroll-triggered reveals
- **Google Fonts**: Poppins typography

## 📁 Project Structure

```
ocdezynz/
├── index.html           # Main page
├── style.css            # Styling & animations
├── README.md            # This file
└── assets/              # Images & media (can be added)
```

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/tradermathews/ocdezynz.git
cd ocdezynz
```

### 2. Open in Browser
Simply open `index.html` in your web browser, or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (if you have http-server)
npx http-server
```

Then visit: `http://localhost:8000`

## 🎯 Key Sections

### Hero
- Full-viewport banner with gradient animated text
- Call-to-action buttons with smooth navigation
- Animated scroll indicator

### Services
- 3-column grid layout (responsive)
- Icon badges with gradient backgrounds
- Hover effects with glow overlays
- Feature list bullets

### Portfolio
- 6 project items in masonry grid
- Category badges (Branding, Design, Video, Graphics, Packaging)
- Smooth hover reveals with overlay content
- Links to contact form for inquiry

### Contact
- Email and phone links (mailto/tel)
- Contact form with validation
- Direct action CTAs from portfolio items

## 📱 Responsive Breakpoints

- **Desktop**: 4-column portfolio grid
- **Tablet** (≤1024px): 3-column grid
- **Mobile** (≤768px): 2-column grid
- **Small Mobile** (≤480px): Single column

## 🎬 Animations & Effects

- **Button Hover**: Gradient transitions + shadow elevation
- **Card Hover**: Lift + glow overlay reveal
- **Portfolio Items**: Staggered fade-in + scale transform on hover
- **Navigation**: Underline animation on hover
- **Scroll Indicator**: Infinite drift animation
- **Form Inputs**: Focus state with dual box-shadow

## 🔧 Customization

### Colors
Edit CSS root variables in `style.css`:
```css
:root {
  --accent: #f48c06;        /* Primary color */
  --accent-alt: #00d2ff;    /* Accent color */
  --text: #f0f0f7;          /* Text color */
  /* ... more variables */
}
```

### Content
- Update contact info in the contact section
- Replace portfolio image URLs with your own projects
- Modify service descriptions and list items

### Fonts
Change the Google Fonts import in `index.html` head section to use different typography.

## 📧 Contact Information

- **Email**: ocdezynz@gmail.com
- **Phone**: +254 792 818 723
- **Location**: Nairobi, Kenya

## 📄 License

This project is the property of OC DEZYNZ. All rights reserved.

---

**Built with precision and creativity by OC DEZYNZ**  
*Crafting premium visual experiences for ambitious brands*
