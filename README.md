# Next.js Landing Page SEO Boilerplate

A production-ready Next.js boilerplate for building high-performance landing pages with SEO optimization, pre-configured dependencies, and a modern theming system.

## Overview

This repository provides a complete initialization of required dependencies and themes using a Next.js boilerplate setup, designed to jumpstart development for any landing page project. Whether you're building a marketing site, product landing page, or business website, this boilerplate gives you a solid foundation to build upon.

## Features

- ⚡ **Next.js** - Latest version with App Router
- 🎨 **shadcn/ui Ready** - Pre-configured to work seamlessly with shadcn for your basic component theme
- 🎯 **SEO Optimized** - Built-in best practices for search engine optimization
- 📱 **Responsive Design** - Mobile-first approach
- 🚀 **Production Ready** - Optimized for performance and deployment
- 🛠️ **Developer Experience** - ESLint, TypeScript, and modern tooling included

## Live Examples

This boilerplate has been successfully used in production for several projects:

- [zarasana.com](https://zarasana.com)
- [babacreates.in](https://babacreates.in)
- [lla-web-reimagined.vercel.app](https://lla-web-reimagined.vercel.app/)

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm/yarn

### Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/nextjs-landing-seo-boilerplate.git
cd nextjs-landing-seo-boilerplate
```

2. Install dependencies:

```bash
pnpm install
```

3. Run the development server:

```bash
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see your landing page.

## Using shadcn/ui

This boilerplate is set up to work with shadcn/ui components. To add components:

```bash
npx shadcn@latest add button
npx shadcn@latest add card
# Add any other components you need
```

Visit [ui.shadcn.com](https://ui.shadcn.com) for the full component library.

## Project Structure

```
├── src/
│   ├── app/          # Next.js app router pages
│   ├── components/   # Reusable React components
│   └── ...
├── public/           # Static assets
└── ...
```

## Customization

1. **Styling**: Modify `src/app/globals.css` and Tailwind configuration
2. **Components**: Add your components in `src/components/`
3. **Pages**: Create new pages in `src/app/`
4. **Theme**: Customize your shadcn theme in your config files

## Deployment

This boilerplate is optimized for deployment on:

- Vercel (recommended)
- Netlify
- Any platform supporting Next.js

```bash
pnpm build
pnpm start
```

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## License

MIT License - feel free to use this boilerplate for your projects.

---

Built with ❤️ for creating beautiful landing pages quickly and efficiently.
