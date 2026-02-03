# Developer Portfolio

A minimal, elegant personal developer portfolio built with React and Vite. Features a fixed sidebar navigation, hero section, project showcase, skills grid, experience timeline, and contact form.

## Framework

Vite 6 + React 19

## Design

Clean light theme with stone-50 background and stone-900 text. Features:

- **Fixed left navigation** with name logo and smooth scroll links
- **Hero section** with large greeting, tagline, and social icon links with hover scale effects
- **Projects grid** (2-column) with gradient placeholders, descriptions, and tech stack pills
- **Skills grid** with icon cards and subtle hover lift animations
- **Experience timeline** with alternating left/right entries and dotted connector
- **Contact section** with input form and email alternative
- **Serif headings** (Playfair Display) paired with sans-serif body (Inter)
- **Generous spacing** (py-20) and subtle shadows throughout

## Running the Portfolio

Configured to run on `0.0.0.0:8080` for k8s HTTPRoute access. The system handles installation and startup automatically.

## Customization

Edit the navigation, hero text, projects, skills, and experience sections in the component files:

- `src/components/Navigation.jsx` - Sidebar navigation and branding
- `src/components/Hero.jsx` - Main greeting and social links
- `src/components/Projects.jsx` - Project showcase grid
- `src/components/Skills.jsx` - Skills icon grid
- `src/components/Experience.jsx` - Experience timeline
- `src/components/Contact.jsx` - Contact form