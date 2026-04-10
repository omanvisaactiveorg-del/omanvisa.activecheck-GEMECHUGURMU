# Oman e-Visa Portal

A modern, responsive web application for checking Oman e-Visa status. This portal displays applicant information including visa number, personal details, travel document information, and employment status.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Professional UI**: Clean, modern interface with authentic Omani branding
- **Real-time Status Display**: Shows visa status with visual indicators
- **Accessible Navigation**: Breadcrumb navigation and comprehensive menu options
- **Bilingual Support**: Arabic and English navigation elements

## Current Applicant Information

- **Visa Number**: 87524416
- **Given Name**: GEMECHU GURMU
- **Family Name**: MUDA
- **Gender**: Male
- **Nationality**: ETHIOPIA
- **Travel Document Number**: EQ2295769
- **Travel Document Expiry Date**: 30-08-2030
- **Occupation**: Domestic worker
- **Status**: Visa is Active ✓

## Tech Stack

- **Frontend**: React 19 with TypeScript
- **Styling**: Tailwind CSS 4
- **Routing**: Wouter (lightweight React router)
- **UI Components**: shadcn/ui with Radix UI
- **Build Tool**: Vite
- **Package Manager**: pnpm

## Getting Started

### Prerequisites

- Node.js 22 or higher
- pnpm (recommended) or npm

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/omanvisaactiveorg-del/oman-visa-portal.git
   cd oman-visa-portal
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   # or
   npm install
   ```

3. **Start development server**
   ```bash
   pnpm dev
   # or
   npm run dev
   ```

4. **Open in browser**
   Navigate to `http://localhost:3000`

## Available Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm preview` - Preview production build locally
- `pnpm check` - Run TypeScript type checking
- `pnpm format` - Format code with Prettier

## Project Structure

```
oman-visa-portal/
├── client/
│   ├── src/
│   │   ├── pages/          # Page components
│   │   ├── components/     # Reusable UI components
│   │   ├── contexts/       # React contexts
│   │   ├── hooks/          # Custom React hooks
│   │   ├── lib/            # Utility functions
│   │   ├── App.tsx         # Main app component
│   │   ├── main.tsx        # React entry point
│   │   └── index.css       # Global styles
│   └── public/             # Static assets
├── server/                 # Backend placeholder
├── shared/                 # Shared types and constants
├── package.json
├── vite.config.ts
└── tsconfig.json
```

## Deployment

### Deploy to Netlify

1. Push to GitHub
2. Connect repository to Netlify
3. Netlify will auto-detect build settings from `netlify.toml`
4. Deploy automatically on push to main branch

See [NETLIFY_DEPLOYMENT.md](./NETLIFY_DEPLOYMENT.md) for detailed instructions.

### Deploy to Other Platforms

This is a static React application and can be deployed to:
- Vercel
- GitHub Pages
- AWS S3 + CloudFront
- Any static hosting service

## Customization

### Update Applicant Information

Edit `client/src/pages/Home.tsx` to update the displayed visa information:

```tsx
// Visa Number
<p className="text-2xl font-bold text-gray-900">87524416</p>

// Given Name
<p className="text-2xl font-bold text-gray-900">GEMECHU GURMU</p>

// Family Name
<p className="text-2xl font-bold text-gray-900">MUDA</p>

// And so on...
```

### Styling

Global styles and design tokens are defined in `client/src/index.css`. Modify CSS variables to customize colors, fonts, and spacing.

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized bundle size (~45KB gzipped)
- Fast page load with Vite
- Responsive images and lazy loading
- CSS-in-JS for dynamic styling

## License

MIT

## Support

For issues or questions, please open an issue on GitHub.

---

**Last Updated**: April 2026
**Version**: 1.0.0
