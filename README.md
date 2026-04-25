# ✈️ Travel Price Comparator

A fast, addictive travel price comparison tool that helps you find the best way to travel across plane, train, and bus options. Compare prices, duration, and get instant recommendations.

## 🎯 Features

✅ **Instant Comparison** - See plane, train, and bus options side-by-side  
✅ **Smart Recommendation** - Algorithm balances price and duration to find the best choice  
✅ **Smooth Animations** - Delightful animations for engaging UX  
✅ **Share Results** - Share your findings with friends  
✅ **Generate Images** - Create shareable comparison images  
✅ **Responsive Design** - Works perfectly on mobile, tablet, desktop  
✅ **No API Required** - Uses simulated data for instant results  

## 📝 Important: Simulated Data

**⚠️ Prices are simulated for demonstration purposes.**

This project uses fake travel prices to showcase the comparison logic and design. It is not connected to real travel booking APIs. Use this as a portfolio project to demonstrate:
- Product logic and algorithm design
- Clean, addictive UX
- Frontend development skills
- Creative problem-solving

## 🚀 How to Use

### Locally
1. Open `index.html` in your browser
2. Enter "From" and "To" cities
3. Click "Compare" to see results

### Try these routes:
- Madrid → Paris
- London → Berlin
- Barcelona → Amsterdam
- Rome → Budapest
- Paris → Vienna

Or enter any two cities to generate random prices!

## 💡 How It Works

### Algorithm
The app uses a **weighted scoring system** to find the best option:

```
Score = (Price / 200) × 60% + (Duration / 20) × 40%
```

This balances price and duration:
- **60% weight** on price (cheaper is better)
- **40% weight** on duration (faster is better)

The option with the lowest score wins.

### Example
```
Madrid → Paris

Plane:  €45, 2h   → Score: 14.4 🏆 WINNER
Train:  €110, 6h  → Score: 38.0
Bus:    €35, 14h  → Score: 35.0
```

The plane wins because it's fast enough and cheaper than train.

## 🎨 Design Principles

This app follows **addictive design psychology**:

1. **Low Friction** - Search box front and center, enter and compare
2. **Instant Gratification** - Results appear immediately with smooth animations
3. **Clear Visual Hierarchy** - Best choice dominates with color and scale
4. **Emotional Rewards** - Savings amount highlighted, animations on interaction
5. **Shareability** - Share button creates social engagement
6. **Curiosity Loop** - Easy to try new routes and explore

## 📱 Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with gradient backgrounds, animations, flexbox
- **Vanilla JavaScript** - No framework dependencies
- **Canvas API** - For image generation

## 🌐 Deploy to Netlify

### Option 1: GitHub Integration
1. Push this folder to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "New site from Git"
4. Select your repository
5. Netlify auto-deploys on every push

### Option 2: Drag & Drop
1. Build/compile if needed (this project needs no build step)
2. Go to [netlify.com/drop](https://netlify.com/drop)
3. Drag the folder into the drop zone
4. Get an instant deploy

### Option 3: Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

**Result:** Live site at `your-project.netlify.app`

## 📊 What This Shows Recruiters

✅ **Product Thinking** - Thoughtful algorithm for recommendations  
✅ **UX/Design Skills** - Clean, modern, responsive interface  
✅ **Frontend Expertise** - HTML/CSS/JS fundamentals  
✅ **Attention to Detail** - Smooth animations, error handling  
✅ **Problem Solving** - Creative approach to travel comparison  
✅ **Ability to Simplify** - Complex idea distilled to essential features  

## 🔄 Future Enhancements

- 📍 Real API integration (Skyscanner, Trainline, FlixBus)
- 🗺️ Interactive map visualization
- ⭐ Save favorite routes
- 📊 Price history and trends
- 🛡️ Travel insurance comparison
- 🎯 Personalized recommendations based on preferences

## 📄 License

Open source - use for portfolio, learning, or commercial projects.

---

**Made with ❤️ for travelers and developers**
