# Note de release — Gzeu/BrandCraft

Bump sugerat din mesajele de commit: **patch** (major = schimbări incompatibile, minor = funcționalități noi, patch = corecții).
Tag sugerat: verifică local cu `git tag --sort=-v:refname | head -5` și alege următoarea versiune; dacă e primul release, începe cu v1.0.0.

## 🔧 Altele
- 🚀 BrandCraft 2026 Pro Edition - Complete Update
- Improve AI prompts for professional logo generation with enhanced style definitions and composition rules
- Update README: Add Vercel deployment, badges, and 2026 features
- Remove PostCSS config - using Tailwind CSS CDN instead
- Add Tailwind CSS script to index.html
- Simplify postcss.config.js - only tailwindcss plugin
- Fix export syntax in postcss.config.js
- Add PostCSS configuration for Tailwind CSS compilation
- Fix invalid JSON syntax in tsconfig.node.json - remove corrupted filename
- Update build script to use vite directly
- Add tsconfig.node.json for TypeScript configuration
- Configure TypeScript for React JSX - add jsx, esModuleInterop, moduleResolution
- Fix React JSX compilation - configure automatic JSX runtime in Vite
- Fix JSX compilation error - add esbuild TSX loader configuration
- Add .vercelignore configuration for Vercel deployment

