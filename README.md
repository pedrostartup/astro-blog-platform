# 🌟 Astro Blog Platform

A modern, SEO-optimized blog platform built with Astro, featuring a sleek dark design with purple undertones. This platform provides a streamlined content management experience through an admin dashboard while delivering exceptional performance and search engine visibility.

![Astro Blog Platform](https://img.shields.io/badge/Astro-5.13.4-purple?style=for-the-badge&logo=astro)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.3-blue?style=for-the-badge&logo=typescript&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## ✨ Features

- 🚀 **Fast Performance**: Built with Astro for optimal loading speeds
- 🎨 **Dark Theme**: Beautiful dark design with purple accent colors
- 📱 **Responsive Design**: Optimized for desktop, tablet, and mobile
- 🔍 **SEO Optimized**: Built-in meta tags, structured data, and XML sitemaps
- 📝 **Content Management**: Admin dashboard for managing posts, categories, and tags
- 📧 **Newsletter Integration**: ConvertKit integration for email subscriptions
- 📊 **Reading Time**: Automatic calculation and display of reading time estimates
- 🏷️ **Categories & Tags**: Organized content with categories and tags
- 📅 **Archive System**: Time-based content organization
- 🔐 **Admin Authentication**: Protected admin area with simple authentication

## 🛠️ Tech Stack

### Frontend
- **[Astro](https://astro.build/)** - Modern web framework for content-driven websites
- **[Tailwind CSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe JavaScript
- **[MDX](https://mdxjs.com/)** - Markdown with JSX support

### Backend & Database
- **[Pocketbase](https://pocketbase.io/)** - Open-source backend with SQLite database
- **SQLite** - Lightweight, serverless database

### Integrations
- **[ConvertKit](https://convertkit.com/)** - Email marketing and newsletter management
- **[Netlify](https://netlify.com/)** - Deployment and hosting platform

### Development Tools
- **Node.js** - JavaScript runtime
- **npm** - Package manager
- **Git** - Version control

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18.0.0 or higher)
- **npm** (v8.0.0 or higher)
- **Git** (for version control)
- **Pocketbase** (for backend - download from [pocketbase.io](https://pocketbase.io/))
- **ConvertKit account** (for newsletter functionality)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/astro-blog-platform.git
cd astro-blog-platform
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

Create a `.env` file in the root directory:

```env
# Pocketbase Configuration
POCKETBASE_URL=http://127.0.0.1:8090
POCKETBASE_ADMIN_EMAIL=your-admin-email@example.com
POCKETBASE_ADMIN_PASSWORD=your-admin-password

# ConvertKit Configuration
CONVERTKIT_FORM_ID=your-convertkit-form-id
CONVERTKIT_API_KEY=your-convertkit-api-key

# Site Configuration
SITE_URL=https://your-domain.com
```

### 4. Set Up Pocketbase Backend

1. **Download Pocketbase** from [pocketbase.io](https://pocketbase.io/)
2. **Run Pocketbase**:
   ```bash
   ./pocketbase serve
   ```
3. **Access Admin Panel** at `http://127.0.0.1:8090/_/`
4. **Create Collections** as specified in the [Database Schema](#database-schema) section

### 5. Configure ConvertKit

1. **Sign up** for a [ConvertKit account](https://convertkit.com/)
2. **Create a form** and get your form ID
3. **Update the form ID** in the components:
   - `src/components/Footer.astro`
   - `src/pages/index.astro`
   - `src/pages/blog/[year]/[month]/[slug].astro`

### 6. Start Development Server

```bash
npm run dev
```

The site will be available at `http://localhost:4321`

## 🧪 Testing the Application

### 1. **Homepage Testing**
- Visit `http://localhost:4321`
- Verify the hero section displays correctly
- Check that recent posts are shown with images
- Test the newsletter signup form

### 2. **Blog Functionality**
- Navigate to `/blog` to see all posts
- Click on individual blog posts to verify routing
- Test pagination if you have more than 6 posts
- Verify reading time estimates are displayed

### 3. **Content Organization**
- Test category pages at `/categories`
- Click on individual categories to filter posts
- Test tag pages at `/tags`
- Click on individual tags to filter posts
- Test archive page at `/archive`

### 4. **Admin Dashboard**
- Access admin at `/admin`
- Verify dashboard statistics display correctly
- Test navigation between admin sections
- Check that all admin links work

### 5. **Responsive Design**
- Test on different screen sizes:
  - Desktop (1200px+)
  - Tablet (768px-1199px)
  - Mobile (<768px)
- Verify mobile menu functionality
- Check touch targets are appropriate

### 6. **SEO Features**
- View page source to verify meta tags
- Check Open Graph and Twitter Card tags
- Verify XML sitemap at `/sitemap-index.xml`
- Test canonical URLs

### 7. **Performance Testing**
- Use browser DevTools to check loading times
- Run Lighthouse audit for performance scores
- Verify images are optimized and loading correctly

## 📁 Project Structure

```
astro-blog-platform/
├── public/
│   ├── images/          # Static images and SVGs
│   └── favicon.svg      # Site favicon
├── src/
│   ├── components/      # Reusable components
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── BlogCard.astro
│   │   └── MarkdownContent.astro
│   ├── layouts/         # Page layouts
│   │   ├── Layout.astro
│   │   └── AdminLayout.astro
│   └── pages/           # Astro pages
│       ├── index.astro
│       ├── blog/
│       ├── categories/
│       ├── tags/
│       ├── archive/
│       └── admin/
├── astro.config.mjs     # Astro configuration
├── tailwind.config.mjs  # Tailwind CSS configuration
├── netlify.toml         # Netlify deployment config
└── package.json
```

## 🗄️ Database Schema

### Posts Collection
```json
{
  "id": "string (auto-generated)",
  "title": "string (required, max: 200)",
  "slug": "string (unique, required, max: 100)",
  "content": "text (required)",
  "excerpt": "text (optional, max: 500)",
  "meta_title": "string (optional, max: 60)",
  "meta_description": "string (optional, max: 160)",
  "featured_image": "file (optional)",
  "featured_image_alt": "string (optional, max: 100)",
  "status": "select (draft, published, archived)",
  "category": "relation (categories)",
  "tags": "relation (tags, multiple: true)",
  "reading_time": "number (calculated)",
  "published_at": "datetime (optional)",
  "created": "datetime (auto)",
  "updated": "datetime (auto)"
}
```

### Categories Collection
```json
{
  "id": "string (auto-generated)",
  "name": "string (required, unique, max: 50)",
  "slug": "string (unique, required, max: 50)",
  "description": "text (optional, max: 200)",
  "color": "string (optional, hex color)",
  "created": "datetime (auto)",
  "updated": "datetime (auto)"
}
```

### Tags Collection
```json
{
  "id": "string (auto-generated)",
  "name": "string (required, unique, max: 30)",
  "slug": "string (unique, required, max: 30)",
  "description": "text (optional, max: 150)",
  "usage_count": "number (calculated, default: 0)",
  "created": "datetime (auto)",
  "updated": "datetime (auto)"
}
```

## 🚀 Deployment

### Netlify Deployment

1. **Connect Repository** to Netlify
2. **Configure Build Settings**:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node version: 18
3. **Set Environment Variables** in Netlify dashboard
4. **Deploy** - Netlify will automatically deploy on every push

### Manual Deployment

```bash
npm run build
# Upload the `dist` folder to your hosting provider
```

## 🎨 Customization

### Colors
Update the color scheme in `tailwind.config.mjs`:
```javascript
colors: {
  primary: {
    // Purple theme colors
  },
  dark: {
    // Dark theme variants
  }
}
```

### Content
- Update site title and description in `src/layouts/Layout.astro`
- Replace ConvertKit form IDs in components
- Add your own images to `public/images/`

### Styling
- Modify Tailwind classes in components
- Add custom CSS in component `<style>` blocks
- Update typography styles in `tailwind.config.mjs`

## 📊 Performance

- **Lighthouse Scores**: 90+ Performance, 95+ Accessibility, 95+ Best Practices, 95+ SEO
- **Core Web Vitals**: Optimized for Google's recommended thresholds
- **Image Optimization**: Automatic optimization with Astro
- **CSS Optimization**: Purged and minified
- **JavaScript**: Tree-shaken and minified

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: Check the [Astro docs](https://docs.astro.build/)
- **Issues**: [GitHub Issues](https://github.com/yourusername/astro-blog-platform/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/astro-blog-platform/discussions)

## 🙏 Acknowledgments

- [Astro](https://astro.build/) for the amazing framework
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS
- [Pocketbase](https://pocketbase.io/) for the backend solution
- [ConvertKit](https://convertkit.com/) for newsletter functionality

---

⭐ **Star this repository if you find it helpful!**
