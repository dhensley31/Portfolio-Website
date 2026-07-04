# Portfolio Website - React Version

This is your portfolio website converted to a modern React application using Vite.

## 📁 Project Structure

```
src/
├── components/
│   ├── Header/          # Navigation header
│   ├── About/           # About section
│   ├── Education/       # Skills and education section
│   ├── Projects/        # Projects showcase
│   └── Footer/          # Footer navigation
├── App.jsx              # Main app component
├── main.jsx             # React entry point
└── index.css            # Global styles
```

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v14.0 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)

### Installation & Development

1. **Install Node.js** if you haven't already
2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm run dev
   ```
   The site will open at `http://localhost:5173`

4. **Build for production:**
   ```bash
   npm build
   ```

## ✨ Features

- **Component-based architecture** - Easy to maintain and extend
- **Responsive design** - Works on all device sizes
- **Fast development with Vite** - Instant HMR (Hot Module Replacement)
- **React Hooks** - State management with hooks
- **FontAwesome icons** - Professional icon library included

## 📝 Customization

### Modify Content

All content is stored in the component files:
- **Header**: `src/components/Header/Header.jsx`
- **About**: `src/components/About/About.jsx`
- **Education/Skills**: `src/components/Education/Education.jsx`
- **Projects**: `src/components/Projects/Projects.jsx`
- **Footer**: `src/components/Footer/Footer.jsx`

### Update Styles

Each component has its own CSS file:
- `src/components/[ComponentName]/[ComponentName].css`
- Global styles: `src/index.css`

### Add New Projects

Edit `src/components/Projects/Projects.jsx` and add items to the `projects` array:

```jsx
const projects = [
  {
    image: 'your-image.png',
    title: 'Project Title',
    description: 'Project description here',
    githubUrl: 'https://github.com/your-repo'
  },
  // Add more projects...
]
```

### Add New Skills

Edit `src/components/Education/Education.jsx` and add items to the `skills` array:

```jsx
const skills = [
  {
    icon: 'fa-brands fa-python',
    name: 'Python',
    title: 'DSA/Machine Learning',
    description: 'Your description here'
  },
  // Add more skills...
]
```

## 🎨 Styling

The app uses CSS with responsive design. All media queries are included for mobile, tablet, and desktop views.

**Color Scheme:**
- Primary gradient: `linear-gradient(to right, #00f, #0f0)` (Blue to Green)
- Background: `#8eb1c2` (Light Blue)
- Text: Black on white, with hover effects

## 📱 Responsive Breakpoints

- **Desktop**: 1280px+
- **Tablet**: 768px - 1279px
- **Mobile**: Under 768px
- **Small Mobile**: Under 600px

## 🚀 Deployment

### Deploy to Vercel (Recommended)
1. Push your code to GitHub
2. Connect your GitHub repo to [Vercel](https://vercel.com)
3. Vercel automatically builds and deploys

### Deploy to Netlify
1. Build: `npm run build`
2. Connect the `dist` folder to [Netlify](https://netlify.com)
3. Deploy!

### Deploy to GitHub Pages
1. Update `package.json` with your repo URL
2. Install gh-pages: `npm install gh-pages --save-dev`
3. Add deploy scripts to package.json
4. Run `npm run deploy`

## 📦 Dependencies

- **react**: ^18.2.0 - UI library
- **react-dom**: ^18.2.0 - React DOM rendering
- **vite**: ^5.0.0 - Build tool (dev dependency)
- **@vitejs/plugin-react**: ^4.3.0 - Vite React support

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## 💡 Tips

- Use React DevTools browser extension for debugging
- The app uses smooth scrolling for all navigation links
- Icons from FontAwesome 6.6.0
- All links maintain the original functionality

## 📄 License

This project maintains all your original content and styling while leveraging React's component architecture for better maintainability.

---

**Original Files Backup**: Your original HTML, CSS, and JS files can be found in the `old-files/` directory if needed.
