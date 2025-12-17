# Portfolio Homepage

A responsive, accessible, and professional portfolio homepage built as part of the **Front End Web Developer** course on Udacity. This project demonstrates proficiency with CSS methodologies, preprocessors, accessibility practices, and advanced CSS techniques.

## 📋 Project Overview

This portfolio homepage features two main sections:
1. **Intro Banner** - Showcases a profile photo, short introduction, and call-to-action buttons
2. **Latest Projects** - Displays three project cards with descriptions and a view all button

The site is fully responsive across all devices and meets **WCAG A and AA accessibility standards**.

## ✨ Features

- **Fully Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **Accessible** - Meets WCAG A and AA standards with:
  - Semantic HTML5 markup
  - ARIA labels and roles
  - Skip to content link
  - Keyboard navigation support
  - Focus indicators
- **Modern CSS Architecture** - Built with SCSS using:
  - BEM methodology
  - Modular component structure
  - CSS custom properties (variables)
  - Mixins for reusability
- **Enhanced Mobile Menu** - Smooth animations and overlay effects
- **Form Validation** - Client-side validation with visual feedback
- **Performance Optimized** - Lazy loading for images
- **SEO Friendly** - Open Graph and Twitter Card meta tags

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **SCSS/SASS** - CSS preprocessor
- **BEM** - Block Element Modifier methodology
- **JavaScript (Vanilla)** - For interactivity
- **Node.js & npm** - Package management

## 📁 Project Structure

```
tareq_elbawab_homepage/
├── dist/
│   └── main.css          # Compiled CSS
├── src/
│   ├── img/              # Images
│   │   ├── profile.jpg
│   │   ├── hero-bg.jpg
│   │   └── project-*.jpg
│   ├── index.html        # Main HTML file
│   └── scss/
│       ├── base/         # Base styles
│       │   ├── _reset.scss
│       │   └── base.scss
│       ├── blocks/       # Component styles
│       │   ├── _header.scss
│       │   ├── _intro-banner.scss
│       │   ├── _projects.scss
│       │   ├── _skills.scss
│       │   ├── _resume.scss
│       │   ├── _contact.scss
│       │   ├── _footer.scss
│       │   └── _button.scss
│       ├── utils/        # Utilities
│       │   ├── _variables.scss
│       │   └── _mixins.scss
│       └── main.scss     # Main SCSS file
├── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. Clone the repository from GitLab:
```bash
git clone <your-gitlab-repository-url>
cd tareq_elbawab_homepage
```

2. Install dependencies:
```bash
npm install
```

### Development

To watch for changes and automatically compile SCSS:
```bash
npm run watch
```

### Build

To compile SCSS for production:
```bash
npm run build
```

### Viewing the Project

Open `src/index.html` in your web browser. For the best experience, use a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server src -p 8000
```

Then navigate to `http://localhost:8000` in your browser.

## 🎨 Design Features

- **Dark Theme** - Modern dark color scheme with gradient backgrounds
- **Smooth Animations** - Transitions and hover effects throughout
- **Mobile-First** - Responsive design starting from mobile viewport
- **Fixed Header** - Sticky navigation with scroll effects
- **Gradient Buttons** - Eye-catching call-to-action buttons
- **Card Layouts** - Clean project card designs with hover effects

## ♿ Accessibility Features

- Semantic HTML5 elements
- ARIA labels and roles
- Skip to main content link
- Keyboard navigation support
- Focus indicators for interactive elements
- Alt text for all images
- Form validation with error messages
- Screen reader friendly structure

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🔧 Customization

### Colors

Edit `src/scss/utils/_variables.scss` to customize the color scheme:

```scss
$color-primary: #3b82f6;
$color-secondary: #ec4899;
$color-bg: #050816;
// ... more variables
```

### Typography

Font family and sizes can be customized in the same variables file.

## 📝 Course Information

This project is part of the **Front End Web Developer Nanodegree Program** on Udacity. It serves as the second project in the course, focusing on:

- CSS methodologies (BEM)
- SCSS preprocessing
- Responsive design
- Accessibility standards
- Advanced CSS techniques

## 👤 Developer

**Tareq Elbawab**  
Gaza, Palestine

## 📄 License

This project is created for educational purposes as part of the Udacity Front End Web Developer course.

## 🙏 Acknowledgments

- Udacity for the course curriculum and project guidelines
- All open-source contributors whose tools and libraries made this project possible

---

**Note**: This is a portfolio project demonstrating web development skills. Feel free to use it as a template for your own portfolio site!

