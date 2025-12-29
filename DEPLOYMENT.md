# Deployment Guide

## Quick Start

### 1. Get API Key

1. Go to https://replicate.com
2. Sign up for a free account
3. Navigate to https://replicate.com/account/api-tokens
4. Create a new API token
5. Copy the token

### 2. Local Setup

```bash
# Install dependencies
npm install

# Create .env.local file
echo "REPLICATE_API_TOKEN=your_token_here" > .env.local

# Run development server
npm run dev
```

### 3. Deploy to Vercel (Free)

1. Push code to GitHub
2. Go to https://vercel.com
3. Click "New Project"
4. Import your GitHub repository
5. Add environment variable:
   - Name: `REPLICATE_API_TOKEN`
   - Value: Your Replicate API token
6. Click "Deploy"

Your app will be live at `https://your-project.vercel.app`

### 4. Deploy to Netlify (Alternative)

1. Push code to GitHub
2. Go to https://netlify.com
3. Click "New site from Git"
4. Connect GitHub and select repository
5. Build settings:
   - Build command: `npm run build`
   - Publish directory: `.next`
6. Add environment variable:
   - Key: `REPLICATE_API_TOKEN`
   - Value: Your token
7. Deploy

### 5. Make it a Mobile App (PWA)

The app is already configured as a PWA. Users can:

**Android:**
1. Open the app in Chrome
2. Tap menu (3 dots)
3. Select "Add to Home Screen"
4. App will appear like a native app

**iOS:**
1. Open the app in Safari
2. Tap Share button
3. Select "Add to Home Screen"
4. App will appear like a native app

### 6. Publish to Play Store (Optional)

1. Deploy to Vercel/Netlify
2. Go to https://www.pwabuilder.com/
3. Enter your app URL
4. Click "Start"
5. Download Android package
6. Submit to Google Play Store

## Cost Management

### Free Tier Limits (Replicate)

- First 100 images: Free
- After that: ~$0.003 per image (FLUX.1-dev)
- Monthly cost for 1000 images: ~$3

### Recommended Pricing Strategy

**Free Tier:**
- 5 images per month
- Watermark on images

**Basic Plan (₹99/month):**
- 50 images per month
- No watermark
- Standard quality

**Pro Plan (₹299/month):**
- 200 images per month
- No watermark
- High quality
- Priority processing

## Monitoring

Track API usage at: https://replicate.com/account/usage

## Troubleshooting

### API Errors
- Check API token is correct
- Verify Replicate account has credits
- Check API rate limits

### Build Errors
- Ensure Node.js 18+ is installed
- Clear `.next` folder and rebuild
- Check environment variables are set

### Image Generation Fails
- Verify product image is valid
- Check image size (max 10MB recommended)
- Try different model if needed

