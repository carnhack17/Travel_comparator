# 🚀 Quick Start Guide

Get your Travel Price Comparator running in 30 seconds.

## 1. Open Locally

```bash
# Navigate to project folder
cd travel-comparator

# Open in browser (pick one)
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

Or simply double-click `index.html` in your file explorer.

## 2. Try It Out

**Search for a route:**
- From: `Madrid`
- To: `Paris`
- Click: "Compare"

**See instant results:**
- ✈️ Plane: €45 — 2h
- 🚆 Train: €110 — 6h
- 🚌 Bus: €35 — 14h
- 🔥 Best: Plane (fast + affordable)

**Try these pre-loaded routes:**
- Madrid → Paris
- London → Berlin
- Barcelona → Amsterdam
- Rome → Budapest
- Paris → Vienna

**Or enter any cities** to generate random prices!

## 3. Test Features

### 📤 Share
Click the "Share" button to:
- Copy text to clipboard
- Share via native iOS/Android share menu
- Send to friends on messaging apps

### 🖼️ Generate Image
Click "Generate Image" to:
- Create a shareable PNG
- Auto-downloads as `travel-comparison-FROM-TO.png`
- Perfect for Instagram/Twitter

### 🔄 New Search
Click "New Search" to clear and try another route.

## 4. Explore the Code

**Structure:**
```
├── index.html       (HTML markup)
├── style.css        (Styling & animations)
├── app.js           (Logic & interactivity)
├── data.json        (Sample data)
├── README.md        (Full documentation)
└── NETLIFY_DEPLOYMENT.md (Hosting guide)
```

**Key files to understand:**

- **app.js - `calculateBestOption()`**: The scoring algorithm
- **app.js - `handleCompare()`**: Main search logic
- **style.css - `.option-card.best`**: Best choice highlighting
- **index.html**: Clean semantic HTML

## 5. Deploy to Live URL

### Option A: Drag & Drop (Easiest)
1. Visit [netlify.com/drop](https://netlify.com/drop)
2. Drag project folder into drop zone
3. Get instant live URL ✅

### Option B: Push to GitHub
```bash
git init
git add .
git commit -m "Travel comparator"
git push origin main
```
Then connect to Netlify in dashboard.

### Option C: CLI
```bash
npm install -g netlify-cli
netlify deploy --prod
```

## 6. Customize

### Change Colors
Edit `style.css`:
```css
/* Change gradient colors */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Add More Routes
Edit `app.js` - add to `routesDatabase`:
```javascript
'tokyo-osaka': {
    plane: { price: 120, duration: 2.5 },
    train: { price: 95, duration: 2.5 },
    bus: { price: 60, duration: 7 }
}
```

### Change Algorithm
Edit `app.js` - modify `scoreOption()`:
```javascript
function scoreOption(option) {
    // Adjust weights to prefer price/speed
    const priceWeight = (option.price / 200) * 70; // More weight on price
    const durationWeight = (option.duration / 20) * 30; // Less weight on duration
    return priceWeight + durationWeight;
}
```

### Update Text
Change any text in `index.html`:
- Title: `<h1 class="title">✈️ Travel Price Comparator</h1>`
- Subtitle: `<p class="subtitle">Find the best way to travel</p>`
- Button: `<button class="btn-primary">Compare</button>`

## 7. Performance Tips

✅ **Already Optimized:**
- No external dependencies
- Pure CSS animations (fast)
- Lightweight JavaScript
- Responsive images with emojis

🔧 **Further Optimization:**
- Minify CSS/JS for production
- Add service worker for offline support
- Lazy load images if adding real content
- Cache routes database

## 8. Mobile Testing

### Test Responsive Design
**Chrome DevTools:**
1. Press F12
2. Click device toggle (top left)
3. Test on iPhone, Android, Tablet

**Key responsive breakpoints:**
- Mobile: < 480px
- Tablet: 480px - 768px
- Desktop: > 768px

All already styled in `style.css`!

## 9. Share With Portfolio

**LinkedIn:**
> "Built a travel price comparison tool showcasing UX design, frontend development, and product thinking. Compares plane/train/bus with smart algorithm balancing price & duration. 🎯"

**GitHub:**
Add to your profile with:
```markdown
## Featured Projects
- [Travel Price Comparator](https://github.com/you/travel-comparator) - Live comparison tool with UI/UX focus
```

**Portfolio Website:**
```html
<a href="https://your-site.netlify.app" target="_blank">
  View Travel Comparator →
</a>
```

## 10. Next Steps

**For Learning:**
- Add real API (Skyscanner, Trainline)
- Add user authentication
- Create data visualization
- Build backend with Node.js

**For Portfolio:**
- Customize colors to match your brand
- Add your own routes and data
- Write a blog post about building it
- Record a demo video

**For Monetization:**
- Add affiliate links to booking sites
- Charge for premium features
- Build SaaS version with accounts

---

## Common Issues

### Nothing happens when I click Compare
- Make sure you entered both cities
- Check browser console (F12) for errors
- Try a pre-loaded route like Madrid → Paris

### Share button doesn't work
- Works best on mobile (iOS/Android)
- Desktop falls back to copy-to-clipboard
- Check that you're on HTTPS (auto on Netlify)

### Image doesn't download
- Check pop-up blocker isn't blocking it
- Try different browser
- Canvas API requires modern browser

### Site looks different on mobile
- This is normal! It's responsive
- Tested on iPhone, Android, tablets
- All features work on mobile

---

## Need Help?

- **Stuck?** Read `README.md` for full documentation
- **Deploying?** Check `NETLIFY_DEPLOYMENT.md` for step-by-step
- **Want to modify?** Look at the code - it's well-commented
- **Found a bug?** Check browser console (F12) for errors

---

**Ready to show off your skills?** 🚀

Deploy to Netlify, share the link, and watch recruiters be impressed!
