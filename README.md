# Responsive Portfolio Website - React Bootstrap

A modern, responsive portfolio website built with React and React Bootstrap. Features a clean design with smooth animations, multiple sections, and excellent mobile responsiveness.

## 🌟 Features

- **Responsive Design** - Perfectly optimized for desktop, tablet, and mobile devices
- **Modern UI** - Built with React Bootstrap components and custom CSS
- **Smooth Animations** - Engaging animations and transitions throughout
- **Navigation** - Sticky navigation bar with smooth scrolling
- **Hero Section** - Eye-catching hero section with call-to-action buttons
- **Portfolio Grid** - Showcase your projects with beautiful cards
- **About Section** - Display your skills categorized by technology
- **Contact Form** - Functional contact form with form validation
- **Social Links** - Footer with social media links
- **SEO Friendly** - Semantic HTML and optimized structure

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

The application will open in your default browser at `http://localhost:3000`

## 📁 Project Structure

```
src/
├── components/
│   ├── Header.jsx          # Navigation component
│   ├── Header.css
│   ├── Hero.jsx            # Hero section
│   ├── Hero.css
│   ├── Portfolio.jsx       # Portfolio projects grid
│   ├── Portfolio.css
│   ├── About.jsx           # About section with skills
│   ├── About.css
│   ├── Contact.jsx         # Contact form
│   ├── Contact.css
│   ├── Footer.jsx          # Footer component
│   └── Footer.css
├── App.jsx                 # Main App component
├── App.css
├── main.jsx                # React entry point
├── index.css               # Global styles
├── vite.config.js          # Vite configuration
├── index.html              # HTML template
└── package.json            # Dependencies
```

## 🎨 Customization

### Colors & Branding

Update the CSS variables in `src/index.css`:

```css
:root {
  --primary-color: #0d6efd;
  --secondary-color: #6c757d;
  --success-color: #198754;
  /* ... more colors ... */
}
```

### Content

- **Header**: Edit navigation links in [src/components/Header.jsx](src/components/Header.jsx)
- **Hero**: Update text and buttons in [src/components/Hero.jsx](src/components/Hero.jsx)
- **Portfolio**: Modify projects array in [src/components/Portfolio.jsx](src/components/Portfolio.jsx)
- **About**: Update skills in [src/components/About.jsx](src/components/About.jsx)
- **Contact**: Customize contact info in [src/components/Contact.jsx](src/components/Contact.jsx)
- **Footer**: Edit footer content in [src/components/Footer.jsx](src/components/Footer.jsx)

## 🛠️ Technologies Used

- **React 18** - UI library
- **React Bootstrap** - Component library
- **Bootstrap 5** - CSS framework
- **Vite** - Build tool and dev server
- **CSS3** - Styling with animations and gradients

## 📦 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## 🌐 Deployment

### Vercel (Recommended)

```bash
npm install -g vercel
vercel
```

### Netlify

```bash
npm run build
# Then deploy the dist folder to Netlify
```

### GitHub Pages

1. Update `package.json` with homepage URL
2. Install `gh-pages`: `npm install --save-dev gh-pages`
3. Add deploy scripts to `package.json`
4. Run: `npm run deploy`

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px

## ✨ Features Breakdown

### Header/Navigation
- Sticky navigation bar with gradient background
- Smooth scroll links to sections
- Mobile-friendly hamburger menu
- Hover animations on nav links

### Hero Section
- Large hero title with subtitle
- Dual call-to-action buttons
- Animated illustration box
- Responsive layout with flexbox

### Portfolio
- 6 showcase projects in a grid layout
- Hover effects with elevation
- Technology badges
- Project preview cards

### About Section
- Personal introduction
- Skills categorized by technology
- Skill cards with hover effects
- Clean typography

### Contact Section
- Functional contact form
- Form validation
- Success message
- Contact information display
- Responsive form layout

### Footer
- Recent projects links
- Social media links
- Copyright information

## 🎯 Performance

- Optimized component re-renders
- CSS animations use transform and opacity for smooth performance
- Lazy loading ready
- Minimal dependencies

## 🔒 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

## 👨‍💻 Author

Your Name - [Your Portfolio](https://yourportfolio.com)

## 📧 Contact

For questions or inquiries, reach out to me at hello@example.com

## 🙏 Acknowledgments

- React Bootstrap for component library
- Vite for fast development experience
- Bootstrap for CSS framework

---

**Happy Coding! 🚀**
