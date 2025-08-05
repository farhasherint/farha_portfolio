# Farha's Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript, showcasing Farha's journey as a BTech student at MEA Engineering College.

## 🌟 Features

- **Responsive Design**: Optimized for all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Mobile navigation, smooth scrolling, form validation
- **Performance Optimized**: Fast loading with optimized assets
- **SEO Friendly**: Semantic HTML structure and meta tags
- **Accessibility**: WCAG compliant design principles

## 📁 Project Structure

```
farha_portfolio/
├── index.html          # Homepage
├── projects.html       # Projects/Feature page
├── style.css          # Main stylesheet
├── script.js          # JavaScript functionality
├── netlify.toml       # Netlify configuration
├── README.md          # Project documentation
└── package.json       # Development dependencies
```

## 🚀 Getting Started

### Prerequisites

- Web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime Text, etc.)
- Git (for version control)
- Node.js (optional, for development server)

### Local Development

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd farha_portfolio
   ```

2. **Open with a local server**
   
   **Option A: Using Python (if installed)**
   ```bash
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser.

   **Option B: Using Node.js (if installed)**
   ```bash
   npx serve .
   ```

   **Option C: Using VS Code Live Server extension**
   - Install the "Live Server" extension
   - Right-click on `index.html` and select "Open with Live Server"

   **Option D: Direct file opening**
   - Simply double-click `index.html` to open in your default browser
   - Note: Some features may not work properly without a server

### Netlify Development

This project is configured for Netlify deployment with the following features:

- **Netlify Dev**: Local development server that mimics Netlify's production environment
- **Form Handling**: Contact form configured for Netlify Forms
- **Redirects**: Proper URL handling for the projects page
- **Headers**: Security and performance headers configured

#### Using Netlify CLI

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Start development server**
   ```bash
   netlify dev
   ```
   This will start a local server at `http://localhost:8888`

3. **Deploy to Netlify**
   ```bash
   netlify deploy
   ```

## 📱 Pages Overview

### Homepage (`index.html`)
- **Hero Section**: Introduction and call-to-action
- **About Section**: Personal information and statistics
- **Education Section**: Academic timeline
- **Skills Section**: Technical and soft skills

### Projects Page (`projects.html`)
- **Projects Grid**: Showcase of 6 sample projects
- **Contact Section**: Contact information and form
- **Interactive Elements**: Project cards with hover effects

## 🎨 Design Features

### Color Scheme
- **Primary**: Linear gradient from #667eea to #764ba2
- **Background**: Clean whites and light grays (#f8f9fa)
- **Text**: Dark grays (#333) for headings, lighter grays (#666) for body text

### Typography
- **Font Family**: Inter (Google Fonts)
- **Weights**: 300, 400, 500, 600, 700
- **Responsive sizing**: Scales appropriately across devices

### Animations
- **Fade-in effects**: Smooth entrance animations for sections
- **Hover states**: Interactive feedback for buttons and cards
- **Smooth scrolling**: Enhanced navigation experience
- **Typing effect**: Dynamic hero title animation

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: 480px to 767px
- **Small Mobile**: Below 480px

## 🛠️ Customization

### Updating Content

1. **Personal Information**: Edit the text content in `index.html`
2. **Projects**: Modify the project cards in `projects.html`
3. **Skills**: Update the skill tags in the skills section
4. **Contact Info**: Change contact details in the contact section

### Styling Changes

1. **Colors**: Modify CSS custom properties in `style.css`
2. **Fonts**: Update the Google Fonts import and font-family declarations
3. **Layout**: Adjust grid and flexbox properties for different layouts

### Adding New Sections

1. Add HTML structure to the appropriate page
2. Create corresponding CSS styles
3. Add any necessary JavaScript functionality
4. Update navigation links if needed

## 🔧 Development Tools

### Recommended VS Code Extensions
- Live Server
- Prettier - Code formatter
- Auto Rename Tag
- CSS Peek
- HTML CSS Support

### Browser Developer Tools
- Use Chrome DevTools or Firefox Developer Tools for debugging
- Test responsive design using device simulation
- Monitor performance with Lighthouse

## 📈 Performance Optimization

- **Minified CSS**: Consider minifying CSS for production
- **Image Optimization**: Compress images before adding
- **CDN Usage**: External resources loaded from CDN
- **Caching**: Netlify headers configured for optimal caching

## 🔒 Security Features

- **Content Security Policy**: Configured in netlify.toml
- **XSS Protection**: Headers set for cross-site scripting prevention
- **Frame Options**: Prevents clickjacking attacks
- **HTTPS**: Enforced through Netlify

## 📞 Contact Form

The contact form is configured to work with Netlify Forms:

- **Validation**: Client-side validation with JavaScript
- **Submission**: Handled by Netlify Forms (when deployed)
- **Notifications**: Visual feedback for form submission
- **Accessibility**: Proper labels and ARIA attributes

## 🚀 Deployment Options

### Netlify (Recommended)
1. Connect your Git repository to Netlify
2. Configure build settings (already set in netlify.toml)
3. Deploy automatically on every push

### Other Platforms
- **Vercel**: Similar to Netlify, great for static sites
- **GitHub Pages**: Free hosting for GitHub repositories
- **Firebase Hosting**: Google's hosting platform
- **Surge.sh**: Simple static site deployment

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or support, please contact:
- **Email**: farha@example.com
- **GitHub**: [Your GitHub Profile]
- **LinkedIn**: [Your LinkedIn Profile]

---

**Built with ❤️ by Farha**

*BTech Student at MEA Engineering College*

