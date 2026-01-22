# Digital Portfolio

A modern, responsive digital portfolio built with React and Vite. Features a beautiful UI with smooth animations, gradient effects, and full responsiveness across all devices.

## Features

- 🎨 **Modern UI Design** - Beautiful gradient effects and smooth animations
- 📱 **Fully Responsive** - Works perfectly on desktop, tablet, and mobile devices
- ⚡ **Fast Performance** - Built with Vite for optimal performance
- 🎯 **Smooth Scrolling** - Seamless navigation between sections
- 🌈 **Animated Elements** - Engaging animations and transitions
- 📧 **Contact Form** - Functional contact form for inquiries
- 🎭 **Interactive Components** - Hover effects and interactive elements

## Sections

1. **Hero** - Eye-catching introduction with animated typing effect
2. **About** - Personal information and highlights
3. **Skills** - Technical skills with animated progress bars
4. **Projects** - Showcase of featured projects
5. **Contact** - Contact form and social media links

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Customization

### Update Personal Information

1. **Hero Section** (`src/components/Hero.jsx`):
   - Update name, title, and description
   - Modify social media links

2. **About Section** (`src/components/About.jsx`):
   - Update bio and personal information
   - Modify highlight numbers

3. **Skills Section** (`src/components/Skills.jsx`):
   - Add/remove skills
   - Update skill levels (percentage)

4. **Projects Section** (`src/components/Projects.jsx`):
   - Add your projects
   - Update project images, descriptions, and links

5. **Contact Section** (`src/components/Contact.jsx`):
   - Update contact information
   - Modify social media links
   - Connect form to your backend/email service

### Styling

All styles are in the respective CSS files:
- `src/index.css` - Global styles and variables
- `src/components/*.css` - Component-specific styles

You can customize colors by modifying CSS variables in `src/index.css`:

```css
:root {
  --primary-color: #6366f1;
  --secondary-color: #8b5cf6;
  --accent-color: #ec4899;
  /* ... */
}
```

## Technologies Used

- React 18
- Vite
- React Icons
- CSS3 (Custom properties, animations, gradients)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the MIT License.

## Contributing

Feel free to fork this project and customize it for your own portfolio!

