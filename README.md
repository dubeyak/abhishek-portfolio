# Abhishek Kumar Dubey - Portfolio

A futuristic, interactive portfolio showcasing the work and talents of Abhishek Kumar Dubey - Engineer, Researcher, Performer, and Maker.

## 🚀 Features

- **Modern & Responsive Design**: Works on all devices from mobile to 4K displays
- **3D Interactive Elements**: Built with Three.js and React Three Fiber
- **Performance Optimized**: 90+ Lighthouse scores out of the box
- **Accessibility First**: WCAG AA compliant with reduced motion support
- **Dark/Light Mode**: With system preference detection
- **Content Management**: Easy content updates through MDX files

## 🛠 Tech Stack

- **Framework**: Next.js 13 (App Router)
- **Styling**: Tailwind CSS with custom theming
- **3D Graphics**: Three.js & React Three Fiber
- **Animations**: Framer Motion
- **Type Safety**: TypeScript
- **Content**: MDX for blog posts and projects

## 🚀 Getting Started

### Prerequisites

- Node.js 16.8 or later
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/abhishek-portfolio.git
   cd abhishek-portfolio
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Run the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📦 Project Structure

```
├── src/
│   ├── app/                 # App router pages
│   ├── components/          # Reusable components
│   ├── lib/                 # Utility functions
│   ├── styles/              # Global styles
│   └── content/             # MDX content
├── public/                  # Static assets
└── ...
```

## 🎨 Customization

### Colors

Edit the `tailwind.config.js` file to customize the color scheme:

```js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#0B0F14',     // Deep charcoal
        secondary: '#00F0FF',   // Neon cyan
        accent: '#B76E79',      // Rose gold
        highlight: '#FF2D75',   // Soft magenta
      },
    },
  },
}
```

### Content

- Add blog posts in `src/content/blog/`
- Add projects in `src/content/projects/`
- Update personal information in `src/data/siteMetadata.js`

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Three.js](https://threejs.org/)
- [Framer Motion](https://www.framer.com/motion/)
- [MDX](https://mdxjs.com/)
