# Car Repair Products Landing Page

A modern, fully responsive landing page for car repair products with WhatsApp integration and optimized image handling.

## 📁 Project Structure

```
Landing pagexamp/
├── Home.html              # Main HTML file with product listings
├── styles.css             # CSS styling and responsive design
├── script.js              # JavaScript for WhatsApp functionality
├── README.md              # Project documentation
└── Pics/                  # Product and brand images
    ├── Car-repair-Pro.png
    ├── car-repair-background.webp
    ├── Engine-oil-4l-helix-ultra-sn-10w-30-high.avif
    ├── Air-filter-set.webp
    ├── Brake-pad-and-disc-kit_1.webp
    ├── Spark-plugs.webp
    ├── Battery 12v.jpg
    └── Transmission fluid synthetic.jpg
```

## ✨ Features

- **Responsive Design**: Fully optimized for desktop, tablet, and mobile devices
- **Optimized Images**: All images properly fitted to their sections with `object-fit: cover`
- **WhatsApp Integration**: Direct messaging CTA button for customer inquiries
- **Product Showcase**: Display 6 car repair products with professional images and prices
- **Features Section**: Highlight 6 key business benefits
- **Modern UI**: Beautiful gradient backgrounds, smooth animations, and hover effects
- **Background Parallax**: Fixed background image in hero section for visual depth
- **Static Content**: Single-language English content for clarity and performance

## 🚀 Quick Start

1. **Open the landing page**: Open `Home.html` in your web browser
2. **View Products**: Scroll through the product section showcasing all 6 repair items
3. **WhatsApp Contact**: Click "Chat on WhatsApp" button in the contact section or any product button to message directly

## 🛠️ Project Features

### Navigation Bar
- Logo with company branding image
- Quick navigation links (Products, Features, Contact)
- Sticky positioning for easy access

### Hero Section
- Background image with parallax effect
- Semi-transparent overlay for text readability
- Call-to-action button

### Products Section
- 6 car repair products displayed in a responsive grid
- High-quality product images with proper aspect ratio handling
- Product descriptions and pricing in Philippine Pesos (₱)
- "Add to Order" buttons that trigger WhatsApp messaging

#### Current Products:
1. **Engine Oil SAE 10W-30** - ₱499.99
2. **Air Filter Kit** - ₱349.99
3. **Brake Pads Set** - ₱399.99
4. **Spark Plugs (4-pack)** - ₱299.99
5. **Battery 12V 100Ah** - ₱899.99
6. **Transmission Fluid** - ₱349.99

### Features Section
- 6 benefit cards highlighting company strengths:
  - Quality Assured
  - Fast Delivery
  - Best Prices
  - Warranty Support
  - Expert Support
  - National Shipping

### Contact Section
- WhatsApp integration button
- Direct messaging capability for inquiries

## 🔧 Customization Guide

### Update WhatsApp Number
Edit the WhatsApp link in `Home.html` (Contact Section):
```html
<a href="https://wa.me/[YOUR_NUMBER]?text=Hi%20I%20am%20interested%20in%20your%20car%20repair%20products"
```
Replace `[YOUR_NUMBER]` with your WhatsApp number (include country code, e.g., 639178123456).

### Modify Product Information
Edit each product card in `Home.html`:
```html
<h3>Product Name</h3>
<p>Product description</p>
<div class="product-price">PXXX.XX</div>
```

### Change Product Images
Replace image paths in the `Pics/` folder:
```html
<img src="Pics/your-image.jpg" alt="Product Name">
```

### Update Logo
Replace `Pics/Car-repair-Pro.png` with your company logo, or modify the logo reference in `Home.html`:
```html
<img src="Pics/your-logo.png" alt="Your Company">
```

### Customize Colors
Edit `styles.css` to change:
- **Primary color**: `#667eea` (purple)
- **Accent color**: `#ff6b6b` (red)
- **WhatsApp green**: `#25D366`
- **Dark background**: `#1a1a1a`

### Change Hero Background
Update the background image URL in `styles.css`:
```css
.hero {
    background-image: url('Pics/your-background.webp');
}
```

## 📱 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Image Optimization Features

### CSS Image Handling
- **object-fit: cover** - Images fill containers without distortion
- **object-position: center** - Focal points remain centered
- **background-size: cover** - Hero background fills entire section
- **background-attachment: fixed** - Parallax effect on scroll
- **Responsive images** - Automatically scale on all devices

### Logo Sizing
- Max height: 50px
- Maintains aspect ratio with `width: auto`
- Proper vertical alignment in navbar

### Product Images
- Uniform 200px height containers
- All image sizes/formats display consistently
- No overflow or distortion

## 📝 Content Notes

- All prices are displayed in Philippine Pesos (₱)
- Single language (English) - no multilingual system
- Static HTML content for faster loading
- WhatsApp is the primary contact method
- No email contact option

## 🔄 How WhatsApp Integration Works

1. User clicks "Chat on WhatsApp" or product button
2. WhatsApp link opens with pre-filled message
3. Message includes product name or general inquiry
4. Customer can modify and send message directly
5. Conversation happens in WhatsApp messaging app

## 📋 Files Description

| File | Purpose |
|------|---------|
| `Home.html` | Main landing page with all sections |
| `styles.css` | All styling, animations, and responsive design |
| `script.js` | WhatsApp click handlers and smooth scrolling |
| `README.md` | This documentation file |

## 🚀 Deployment Tips

1. Replace WhatsApp number with your actual number
2. Ensure all images in `Pics/` folder are optimized
3. Test on mobile devices before going live
4. Consider using WebP format for images to reduce file size
5. Add Google Analytics or similar tracking if needed

## 🤝 Support & Maintenance

To modify or enhance the landing page:
- Edit HTML content directly for text changes
- Use `styles.css` for design modifications
- Update `script.js` for additional interactivity
- Keep product information current in the HTML

Enjoy your car repair products landing page!

By Tshiamo Mokete.