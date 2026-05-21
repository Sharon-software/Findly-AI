# 🔎 Findly — AI-Powered Universal Shopping Assistant

Project link: https://findlyai-shopping-a-dxic.bolt.host/

Findly is an AI-powered shopping assistant that lets users search real products across multiple stores, compare prices, track items, and receive deal alerts — all in one modern, responsive web app.

---

## 🚀 Features

### 🛍️ Smart Product Search
- Search real products across multiple categories
- Supports furniture, electronics, clothing, beauty, sports, food, cars, and more
- Real-time results powered by SerpAPI Google Shopping

### 🇿🇦 South Africa Support
- Fully localized for South Africa
- Prices displayed in **South African Rand (ZAR)**
- Prioritizes South African retailers like:
  - Takealot
  - Makro
  - Game
  - Superbalist
  - Incredible Connection
  - Loot
  - Woolworths
  - Checkers
  - Dis-Chem

---

### 🤖 AI Shopping Assistant
- Chat-based AI assistant for shopping help
- Users can ask:
  - “Find me a couch under R5000”
  - “Best laptops for students”
  - “Cheap running shoes in South Africa”
- Provides recommendations and search guidance

---

### ⭐ Product Tracking & Alerts
- Save products to wishlist
- Track product prices
- Receive price drop alerts
- Get notified when products become available or change price

---

### 👤 User Accounts & Sync
- Sign up / Sign in functionality
- Cross-device syncing (mobile, desktop, tablet)
- Persistent user data across sessions

Includes:
- Wishlist sync
- Search history sync
- Tracked product sync

---

### 📊 Analytics System
- Tracks user behavior for personalization:
  - product clicks
  - search queries
  - wishlist activity
  - engagement patterns
- Enables future AI recommendations and optimization

---

## 🎨 UI Design

### Theme
- Background: `#1a0a00` (near-black)
- Cards: `#2a1500` (dark brown)
- Accent: `#FF9F1C` (amber)
- Text: white

### Layout
- Responsive grid system
- Mobile-first design
- Clean modern ecommerce UI
- Floating AI chat assistant

---

## 🧠 Tech Stack (Recommended)

- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS
- Framer Motion (animations)
- SerpAPI (Google Shopping)
- OpenAI API (chat assistant)
- Supabase or Firebase (auth + database)

---

## 🔐 Environment Variables

Create a `.env` file:

```env
SERPAPI_KEY=your_key_here
OPENAI_API_KEY=your_key_here
DATABASE_URL=your_database_url
________________________________________
🔍 How It Works
1.	User searches for a product 
2.	SerpAPI fetches real-time shopping results 
3.	App filters and prioritizes South African stores 
4.	Prices are converted/displayed in ZAR 
5.	AI assistant helps refine searches or recommend products 
6.	Users can save or track products 
7.	Alerts notify users of price changes 
________________________________________
📱 Core Pages
•	Home (Search + Trending products) 
•	Deals 
•	Trending 
•	Product results page 
•	User dashboard (wishlist + tracking) 
•	AI chat assistant panel 
________________________________________
💡 Future Enhancements
•	Price comparison engine 
•	Advanced AI recommendations 
•	Browser extension 
•	Mobile app (React Native) 
•	Deal prediction system 
•	Voice search 
________________________________________
⚠️ Notes
•	Product data depends on SerpAPI Google Shopping availability 
•	South African product coverage may vary by category 
•	Affiliate system can be added later for monetization 

