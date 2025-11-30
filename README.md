# Image Gallery with Slider (Next.js)

This project is a simple Next.js application that fetches images from the Picsum API
and displays them in a responsive gallery. Clicking an image opens a modal slider
with previous/next navigation and keyboard support.

## Features
- Responsive grid gallery
- Fetch data from Picsum API
- Modal slider with prev/next and keyboard navigation (Esc, Arrow keys)
- Loading and error states

## How to run
1. Install dependencies:
```bash
npm install
```

2. Run development server:
```bash
npm run dev
```

3. Open http://localhost:3000

## Notes
- This is built with the pages/ router for simplicity.
- Images are served directly from Picsum. No auth required.

