# Quick Setup Guide

## Step 1: Install Dependencies

```bash
npm install
```

## Step 2: Get Replicate API Token

1. Visit https://replicate.com
2. Sign up (free account)
3. Go to https://replicate.com/account/api-tokens
4. Create a new token
5. Copy the token

## Step 3: Configure Environment

Create a file named `.env.local` in the root directory:

```env
REPLICATE_API_TOKEN=r8_your_token_here
```

## Step 4: Run the App

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Step 5: Test the App

1. Upload a product image
2. Select a model (man/woman/boy/girl)
3. Select a background
4. Click "Generate Advertisement"
5. Wait for AI processing (~10-15 seconds)
6. Download or share the result

## Troubleshooting

### "Missing API Token" Error
- Make sure `.env.local` exists
- Verify token starts with `r8_`
- Restart the dev server after adding token

### "Rate Limit Exceeded" Error
- You've made too many requests
- Wait 1 hour or upgrade Replicate account

### Image Generation Fails
- Check product image is valid (JPG/PNG)
- Try a different image
- Check Replicate account has credits

### Build Errors
- Delete `node_modules` and `.next` folders
- Run `npm install` again
- Make sure Node.js 18+ is installed

## Next Steps

- Deploy to Vercel (see DEPLOYMENT.md)
- Customize UI colors/styles
- Add more models or backgrounds
- Implement user authentication (optional)

