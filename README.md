# Product Visualizer - AI Fashion Advertisement Generator

A cost-effective, AI-powered web application that helps small business owners create professional product advertisements by combining product photos with models and backgrounds.

## Features

- 📸 **Product Upload**: Upload product photos from camera or gallery
- 👤 **Model Selection**: Choose from man, woman, boy, or girl models
- 🖼️ **Background Selection**: Select from natural, temple, wedding, studio, urban, or beach backgrounds
- ✨ **AI Generation**: Uses Replicate API for cost-effective image generation
- 📥 **Download & Share**: Download generated images or share directly to social media
- 📱 **PWA Support**: Works as a mobile app (installable on Android/iOS)
- 🌐 **Browser Compatible**: Works on all modern browsers

## Tech Stack

- **Frontend**: Next.js 14 (React)
- **AI Service**: Replicate API (FLUX.1-schnell model)
- **Styling**: CSS (no external dependencies)
- **Deployment**: Vercel (free tier) or any static hosting

## Cost Analysis

### Development Cost: **FREE**
- All tools and frameworks are open-source

### Hosting Cost: **FREE** (Vercel Free Tier)
- Unlimited bandwidth
- Automatic HTTPS
- Global CDN

### AI API Cost: **~$0.01-0.05 per image**
- Replicate FLUX.1-schnell: ~$0.01 per generation
- Alternative: Stability AI (~$0.02-0.05 per image)
- Monthly cost for 1000 images: ~$10-50

### Total Monthly Cost (1000 users, 1 image each): **~$10-50**

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure API Key

Create a `.env.local` file in the root directory:

```env
REPLICATE_API_TOKEN=your_replicate_api_token_here
```

Get your API token from: https://replicate.com/account/api-tokens

### 3. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 4. Build for Production

```bash
npm run build
npm start
```

## Deployment

### Option 1: Vercel (Recommended - Free)

1. Push your code to GitHub
2. Import project in Vercel
3. Add `REPLICATE_API_TOKEN` in environment variables
4. Deploy!

### Option 2: Netlify

1. Push your code to GitHub
2. Import project in Netlify
3. Add `REPLICATE_API_TOKEN` in environment variables
4. Deploy!

### Option 3: Play Store (PWA)

1. Deploy to Vercel/Netlify
2. Use PWA Builder (https://www.pwabuilder.com/) to generate Android APK
3. Submit to Play Store

## Usage

1. **Upload Product**: Click or drag to upload a product photo
2. **Select Model**: Choose the model type (man/woman/boy/girl)
3. **Select Background**: Choose a background theme
4. **Generate**: Click "Generate Advertisement" and wait for AI processing
5. **Download/Share**: Download the result or share to social media

## Cost Optimization Tips

1. **Use Replicate FLUX.1-schnell**: Fastest and cheapest option (~$0.01/image)
2. **Implement caching**: Cache similar requests to reduce API calls
3. **Rate limiting**: Limit free users to 5 images/day
4. **Subscription tiers**: 
   - Free: 5 images/month
   - Basic: ₹99/month - 50 images
   - Pro: ₹299/month - 200 images

## Future Enhancements

- [ ] Add more model poses and styles
- [ ] Custom background upload
- [ ] Batch processing
- [ ] Image editing tools (crop, adjust)
- [ ] Template library
- [ ] User accounts (optional, for subscription)
- [ ] Local AI model support (for offline use)

## Support

For issues or questions, please open an issue on GitHub.

## License

MIT License - Free to use and modify

