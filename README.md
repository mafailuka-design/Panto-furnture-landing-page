# Panto Furniture Landing Page

A modern, responsive furniture e-commerce landing page built with HTML, CSS, and Tailwind CSS. This project showcases a sleek and minimalistic design approach for a high-end furniture brand.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Sections](#sections)
- [Customization](#customization)
- [Browser Support](#browser-support)
- [License](#license)

## 🎯 Overview

Panto is a premium furniture brand landing page designed to provide an elegant and user-friendly experience. The page features a modern minimalist aesthetic with a warm color scheme (orange accents) and responsive design that works seamlessly across all devices.

## ✨ Features

- **Fully Responsive Design** - Mobile-first approach with breakpoints for all screen sizes
- **Hero Section** - Eye-catching banner with search functionality
- **Product Showcase** - Grid display of best-selling furniture items with pricing and ratings
- **Features Section** - "Why Choose Us" section highlighting key benefits
- **Experience Section** - Information about premium materials and craftsmanship
- **Testimonials** - Customer reviews with avatars and star ratings
- **Smooth Navigation** - Intuitive menu with furniture categories
- **Shopping Cart Integration** - Cart badge with item counter
- **Modern UI Components** - Rounded cards, gradients, and smooth shadows
- **Accessibility Ready** - Semantic HTML structure

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| HTML5 | - | Page structure and semantic markup |
| CSS3 | - | Styling and layout (compiled from Tailwind) |
| Tailwind CSS | v4.3.0 | Utility-first CSS framework |

## 📁 Project Structure

```
Panto-furnture-landing-page/
├── index.html          # Main HTML file with page structure
├── input.css           # Tailwind CSS configuration input
├── output.css          # Compiled Tailwind CSS (production)
├── public/             # Static assets (images)
│   ├── rec.jpg         # Hero background image
│   ├── Bag (1).png     # Shopping cart icon
│   ├── Frame 48095395.png  # Search icon
│   ├── Group 3742.png  # Product images
│   ├── exp/            # Experience section images
│   └── ...             # Other assets
└── README.md           # This file
```

## 🚀 Getting Started

### Prerequisites

No external dependencies required! This is a static HTML/CSS project.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/mafailuka-design/Panto-furnture-landing-page.git
```

2. Navigate to the project directory:
```bash
cd Panto-furnture-landing-page
```

3. Open `index.html` in your web browser:
   - Simply double-click the `index.html` file, or
   - Use a local server (recommended for better performance):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Python 2
     python -m SimpleHTTPServer 8000
     
     # Using Node.js (http-server)
     npx http-server
     ```

Then navigate to `http://localhost:8000` in your browser.

## 📄 Sections

### 1. **Hero Section**
- Full-screen background image with gradient overlay
- Brand name "Panto" in header
- Navigation menu with category dropdown
- Shopping cart with item counter
- Centered headline about minimalist interior design
- Subtitle with description
- Search bar for furniture search

### 2. **Why Choose Us**
- Four-column grid layout (responsive)
- Highlights key benefits:
  - Luxury Facilities
  - Affordable Price
  - Quality Choices
- Call-to-action links ("More Info ➜")

### 3. **Best Selling Products**
- Product category filter (Chair, Beds, Sofa, Lamp)
- 4-column product grid with:
  - Product images
  - Product name and category
  - 5-star ratings
  - Price display
  - Add to cart button
- Featured products:
  - Sakarias Armchair ($392)
  - Baltsar Chair ($299)
  - Anjay Chair ($519)
  - Nyantuy Chair ($921)

### 4. **Experience**
- Left: Showcase image with layered background elements
- Right: Text content about premium materials and craftsmanship
- Emphasizes professional design and quality

### 5. **Materials**
- Reverse layout from Experience section
- Left: Detailed text about material quality
- Right: Showcase images with decorative elements
- Highlights the brand's commitment to quality

### 6. **Testimonials**
- 3-column grid of customer reviews
- Each card includes:
  - Background image
  - Customer avatar
  - Customer name
  - Profession/title
  - Testimonial quote
  - 5-star rating
- Features Indonesian customer testimonials

### 7. **Footer**
- Brand information
- Service links (Email Marketing, Campaigns, Branding)
- Furniture categories
- Social media links (Facebook, Twitter, Instagram)
- Copyright and legal links

## 🎨 Design Features

### Color Scheme
- **Primary Orange**: `#FF7A00` (Orange-500) - Accent color for CTA elements
- **Dark Backgrounds**: Slate-950 for contrast
- **Neutral Grays**: Gray-50 to Gray-800 for text hierarchy
- **White**: Clean backgrounds for cards and overlays

### Responsive Breakpoints
- **Mobile (sm)**: 640px and up
- **Tablet (md)**: 768px and up
- **Desktop (lg)**: 1024px and up
- **Large Desktop (xl)**: 1280px and up

### Typography
- **Headings**: Bold and Extra Bold (700-800 weight)
- **Body Text**: Medium weight (500) for balance
- **Font Stack**: System UI sans-serif for optimal performance

## 🔧 Customization

### Updating Products
Edit the product cards in the "Best Selling Products" section:
```html
<!-- Card Example -->
<div class="rounded-3xl bg-gray-50">
  <div class="flex justify-center">
    <img src="/public/Group 3742.png" alt="">
  </div>
  <div class="bg-white p-6 rounded-b-3xl">
    <p class="text-gray-400">Chair</p>
    <h3 class="font-bold">Product Name</h3>
    <p>★★★★★</p>
    <p class="font-bold">$ Price</p>
  </div>
</div>
```

### Changing Colors
Update the hex color values in utility classes:
```html
<!-- Example: Change primary accent color -->
class="text-orange-500"  <!-- Current orange -->
class="text-blue-500"    <!-- Change to blue -->
```

### Adding New Sections
1. Add a new `<section>` element in the HTML
2. Use existing Tailwind classes for consistency
3. Rebuild CSS if using custom Tailwind configuration

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Opera (latest)

Mobile browsers:
- iOS Safari
- Chrome Mobile
- Samsung Internet

## 🎯 Performance Tips

- Optimize images in the `/public` folder for faster loading
- Consider lazy-loading images for better performance
- Use a CDN for hosting static assets
- Minify CSS/HTML for production deployment

## 📝 Image Assets Required

Ensure these image paths exist or update them accordingly:
- `/public/rec.jpg` - Hero section background
- `/public/Bag (1).png` - Shopping cart icon
- `/public/Frame 48095395.png` - Search icon
- `/public/Group 3742.png`, `Group 3742(3).png`, etc. - Product images
- `/public/exp/` - Experience section images
- Social media icons for footer

## 🔄 Build Process

If modifying Tailwind CSS:

```bash
# Install dependencies (if using Tailwind CLI)
npm install -D tailwindcss

# Watch mode for development
npx tailwindcss -i ./input.css -o ./output.css --watch

# Build for production
npx tailwindcss -i ./input.css -o ./output.css --minify
```

## 🚀 Deployment

### GitHub Pages
1. Push code to GitHub
2. Enable GitHub Pages in repository settings
3. Select the main branch as source

### Other Hosting
- Vercel: Connect repository for automatic deployment
- Netlify: Drop folder or connect Git repository
- Traditional hosting: FTP upload the files

## 💡 Future Enhancements

- [ ] Add JavaScript for interactive shopping cart
- [ ] Implement product filtering functionality
- [ ] Add product detail pages
- [ ] Integrate payment system
- [ ] Add newsletter subscription form
- [ ] Implement search functionality
- [ ] Add product comparison feature
- [ ] Customer account dashboard

## 📧 Contact & Support

For questions or suggestions about this project:
- GitHub: [@mafailuka-design](https://github.com/mafailuka-design)
- Repository: [Panto Furniture Landing Page](https://github.com/mafailuka-design/Panto-furnture-landing-page)

## 📄 License

This project is open source. Feel free to use, modify, and distribute as needed.

---

**Created by**: mafailuka-design  
**Last Updated**: May 2026  
**Framework**: Tailwind CSS v4.3.0
