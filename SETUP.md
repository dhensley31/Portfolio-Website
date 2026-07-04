# SETUP INSTRUCTIONS

## Quick Start Guide

Your portfolio website has been successfully converted to React! Follow these steps:

### Step 1: Install Node.js
1. Visit https://nodejs.org/
2. Download the LTS (Long Term Support) version
3. Run the installer and follow the prompts
4. Verify installation by opening PowerShell and running:
   ```
   node --version
   npm --version
   ```
   You should see version numbers for both.

### Step 2: Install Dependencies
Open PowerShell in your project folder and run:
```
npm install
```
This will install React, Vite, and all other dependencies.

### Step 3: Start Development Server
In PowerShell, run:
```
npm run dev
```
The terminal will show you the local URL (usually http://localhost:5173)

### Step 4: View Your Portfolio
Open the URL in your browser and you'll see your React-based portfolio!

---

## Project Structure

```
📦 Portfolio-Website-main
├── 📁 src/                      # React source code
│   ├── 📁 components/           # React components
│   │   ├── Header/              # Navigation header
│   │   ├── About/               # About section
│   │   ├── Education/           # Skills section
│   │   ├── Projects/            # Projects showcase
│   │   └── Footer/              # Footer
│   ├── App.jsx                  # Main component
│   ├── main.jsx                 # React entry point
│   └── index.css                # Global styles
├── index.html                   # HTML entry point
├── package.json                 # Dependencies & scripts
├── vite.config.js               # Vite configuration
└── README.md                    # Documentation
```

---

## Available Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview
```

---

## Key Changes from Original

✅ **Component-Based Structure** - Each section is now a reusable component
✅ **React Hooks** - State management for mobile menu toggle
✅ **Vite Build Tool** - Much faster build times
✅ **Same Styling** - All CSS preserved with responsive design
✅ **Same Functionality** - All buttons and links work the same way
✅ **Easy to Maintain** - Modular component architecture

---

## Making Changes

### Edit Content
All text content is defined in the component files:
- Edit `src/components/[Component]/[Component].jsx`

### Edit Styles
Each component has its own CSS file:
- `src/components/[Component]/[Component].css`

### Add New Projects
Edit the `projects` array in `src/components/Projects/Projects.jsx`

### Add New Skills
Edit the `skills` array in `src/components/Education/Education.jsx`

---

## Troubleshooting

**"npm: command not found"**
- Node.js is not installed. Download from nodejs.org

**"Port 5173 already in use"**
- Another app is using this port. Change it:
  ```
  npm run dev -- --port 3000
  ```

**Styles not loading**
- Make sure CSS imports are correct in component files
- Check browser console for error messages

**Images not showing**
- Images must be in the `public/` folder (create if needed)
- Or place them in the same folder as the components

---

## Next Steps

1. Install Node.js if you haven't already
2. Run `npm install`
3. Run `npm run dev`
4. Start customizing your portfolio!

For more details, see README.md
