# Icon Setup Instructions

The app needs PWA icons for mobile installation. Since image files can't be generated automatically, follow these steps:

## Option 1: Use Online Icon Generator (Recommended)

1. Go to https://realfavicongenerator.net/
2. Upload a logo or use a simple design
3. Generate all sizes
4. Download the package
5. Extract and place these files in the `public` folder:
   - `favicon.ico`
   - `icon-192.png` (192x192 pixels)
   - `icon-512.png` (512x512 pixels)

## Option 2: Create Simple Icons

Use any image editor (Canva, Photoshop, GIMP) to create:

1. **favicon.ico**: 32x32 or 64x64 pixels
2. **icon-192.png**: 192x192 pixels
3. **icon-512.png**: 512x512 pixels

Design suggestions:
- Use a camera icon 📷
- Use "PV" text (Product Visualizer)
- Use a simple geometric design
- Use your brand colors

## Option 3: Use Placeholder (For Testing)

For quick testing, you can use any square image and rename it. The app will work without proper icons, but PWA installation won't look professional.

## Quick Test Icons

If you just want to test, create simple colored squares:
- Red square for favicon.ico
- Blue square for icon-192.png  
- Green square for icon-512.png

The app will function correctly, but users won't see proper icons when installing.

