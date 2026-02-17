# ShopHub - Amazon-Style Landing Page

A modern, responsive landing page inspired by Amazon's design. Perfect for learning HTML, CSS, and JavaScript!

## 📁 Project Structure

```
LANDING PAGE/
├── index.html      # Main HTML file with page structure
├── style.css       # Complete styling and responsive design
├── script.js       # Interactive functionality
└── README.md       # This file
```

## 🚀 Getting Started

### How to View
1. Open `index.html` in any web browser
2. Or right-click on `index.html` and select "Open with" → your favorite browser

### Features Included

#### ✅ Header Section
- Logo with branding
- Search bar for product search
- Account and Cart sections with counters
- Sticky header (stays on top while scrolling)

#### ✅ Navigation Menu
- Multiple category links
- Hover effects and smooth transitions
- Responsive dropdown behavior

#### ✅ Hero Banner
- Eye-catching gradient background
- Call-to-action "Shop Now" button
- Welcoming message

#### ✅ Categories Section
- 6 product categories in grid layout
- Colorful gradient backgrounds
- Hover animations
- Clickable cards

#### ✅ Featured Products
- Product grid with 6 items
- Product images, names, and prices
- Star ratings with review counts
- "Add to Cart" buttons
- Hover effects and animations

#### ✅ Today's Deals
- Special discount section
- Discount badges showing percentage off
- Original and sale prices
- Deal highlights

#### ✅ Newsletter Signup
- Email subscription form
- Call-to-action text
- Dark themed section

#### ✅ Footer
- Multiple footer sections (About, Customer Service, Legal, Social)
- Footer links organized by category
- Copyright and company info
- Mobile responsive

## 🎨 Customization Guide

### Change Colors
Edit `style.css` and look for these color variables:
- **Primary Orange**: `#ff9900` (Amazon-style)
- **Dark Background**: `#131921` or `#232f3e`
- **Text Color**: `#333` or `#000`

Example: Replace all `#ff9900` with your brand color:
```css
.logo h1 { color: #your-color; }
.search-btn { background-color: #your-color; }
```

### Change Website Name
In `index.html`, replace "ShopHub" with your company name:
- Line 5: `<title>` tag
- Line 12: Logo section
- Line 114: Newsletter heading
- Line 263: Footer copyright

### Add Your Own Products
In `index.html`, duplicate product cards and update:
```html
<div class="product-card">
    <div class="product-image"></div>
    <h3>Your Product Name</h3>
    <p class="price">$99.99</p>
    <div class="rating">
        <span class="stars">★★★★★</span>
        <span class="reviews">(100 reviews)</span>
    </div>
    <button class="add-to-cart">Add to Cart</button>
</div>
```

### Add Product Images
1. Create an `images/` folder in your project
2. Add your product images there
3. Update CSS in `style.css`:
```css
.product-image {
    background: url('images/product-name.jpg') center/cover;
}
```

### Customize Deals Section
Edit the deal cards with:
- Different discount percentages
- Your actual product prices
- Custom product names

## 📱 Responsive Design

The page is fully responsive and tested on:
- ✅ Desktop (1400px and above)
- ✅ Tablet (768px - 1024px)
- ✅ Mobile (480px - 767px)
- ✅ Small Mobile (below 480px)

## ⚙️ Interactive Features

### JavaScript Functionality Included:
1. **Add to Cart Counter** - Tracks items added
2. **Search Bar** - Functional search input with feedback
3. **Newsletter Signup** - Email subscription handling
4. **Category Navigation** - Clickable category cards
5. **Product Details** - Quick view on product click
6. **Account & Cart Links** - Navigation placeholders
7. **Footer Links** - All interactive elements

### How to Use Interactive Features:
- Click "Add to Cart" buttons to increase cart count
- Use search bar to search for products
- Click categories to see products
- Subscribe to newsletter
- Click products for more details

## 🛠️ Code Learning Points

### HTML Concepts Used:
- Semantic HTML5 elements (`<header>`, `<nav>`, `<section>`, `<footer>`)
- Form elements (`<input>`, `<button>`)
- Grid and flex layouts
- Meta tags for responsiveness

### CSS Concepts Used:
- CSS Grid for layout (`grid-template-columns`)
- Flexbox for alignment (`display: flex`)
- Media queries for responsive design
- Linear gradients for backgrounds
- CSS transitions and animations
- Box shadows and hover effects
- CSS positioning (sticky header)

### JavaScript Concepts Used:
- DOM manipulation (`querySelectorAll`, `addEventListener`)
- Event handling (click, keypress)
- Conditional statements
- String interpolation
- Array methods (forEach)
- Alert dialogues

## 🎯 Learning Objectives Achieved

✅ **HTML Structure** - Proper semantic layout
✅ **CSS Styling** - Colors, gradients, spacing, animations
✅ **Responsive Design** - Mobile-first approach
✅ **JavaScript Interaction** - Event listeners and DOM manipulation
✅ **Professional Layout** - Grid, flexbox, sections
✅ **User Experience** - Hover effects, animations, feedback
✅ **Accessibility** - Proper semantic HTML, alt considerations
✅ **Code Organization** - Modular, well-commented code

## 🎨 Color Palette Reference

```
Primary Orange:    #ff9900 (Calls-to-action)
Dark Navy:        #131921 (Header/Footer background)
Medium Navy:      #232f3e (Navigation background)
Light Gray:       #f5f5f5 (Body background)
White:            #ffffff (Cards)
Dark Text:        #333333 (Paragraphs)
Light Text:       #999999 (Secondary text)
Success Red:      #c41e3a (Deal prices)
```

## 📚 Resources for Further Learning

- **HTML Reference**: MDN Web Docs HTML Elements
- **CSS Reference**: CSS-Tricks, MDN Web Docs CSS
- **JavaScript**: JavaScript.info, MDN Web Docs JS
- **Design Inspiration**: Amazon, eBay, Flipkart

## 🔧 Extended Features (Optional Additions)

To enhance your landing page, you can add:
1. **Product filters** - Filter by price, rating, category
2. **Shopping cart page** - Full cart management
3. **Product detail pages** - Individual product pages
4. **User accounts** - Login and profile pages
5. **Backend integration** - Connect to a database
6. **Payment system** - Integrate payment gateway
7. **Reviews system** - Add customer reviews
8. **Wishlists** - Save favorite products

## 🐛 Troubleshooting

**Images not showing?**
- Make sure image files are in the correct path
- Update the background-image URLs in CSS

**Layout breaking on mobile?**
- Check viewport meta tag in HTML head
- Test in browser's mobile view (F12)

**Colors not changing?**
- Clear browser cache (Ctrl+Shift+Delete)
- Use browser DevTools to inspect and modify

**JavaScript not working?**
- Check browser console (F12 → Console)
- Ensure script.js is in the same folder as index.html

## 📄 License

This is an educational project - free to use, modify, and share for learning purposes.

## 💡 Tips for Better Design

1. **Alignment** - Use grid gaps consistently
2. **Padding** - Maintain proper spacing around elements
3. **Colors** - Limit palette to 3-4 main colors
4. **Typography** - Use 2-3 font sizes maximum
5. **Whitespace** - Don't overcrowd the page
6. **Consistency** - Keep button and card styles uniform
7. **Loading** - Optimize images for faster loading
8. **Testing** - Test on real devices, not just browsers

---

**Happy Coding! 🚀**

For questions or improvements, feel free to modify and experiment with the code. The best way to learn is by doing!
