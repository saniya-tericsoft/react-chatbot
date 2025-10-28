# How to Embed the Chatbot

## Quick Start

1. **Start the React development server:**
   ```bash
   npm start
   ```
   This will start the chatbot on `http://localhost:3000`

2. **Open the demo page:**
   Open `simple-embed.html` or `demo-page.html` in your browser

3. **Test the chatbot:**
   Click the floating button in the bottom-right corner

## Files Created

- **`demo-page.html`** - Full demo page with styled content
- **`simple-embed.html`** - Minimal example page
- **`public/embed.html`** - Embed template (used by iframe)

## How It Works

The embedding uses an iframe approach:

```html
<iframe 
    src="http://localhost:3000" 
    style="position: fixed; bottom: 0; right: 0; width: 100%; height: 100%; border: none; z-index: 9999; pointer-events: none; background: transparent;"
    id="janoo-chatbot-iframe"
    title="Janoo AI Chatbot"
    scrolling="no">
</iframe>
```

### Key Features:

1. **Transparent Background**: The iframe has `background: transparent` so only the chatbot is visible
2. **Pointer Events**: Set to `none` by default, enabled in bottom-right corner via JavaScript
3. **Full Coverage**: Covers entire page but doesn't block interaction with your content
4. **Fixed Position**: Stays in bottom-right corner while scrolling

## For Production

1. **Build the React app:**
   ```bash
   npm run build
   ```

2. **Deploy the built files** to your server (e.g., `https://yourdomain.com/chatbot/`)

3. **Update the iframe src** in your HTML:
   ```html
   <iframe src="https://yourdomain.com/chatbot/" ... ></iframe>
   ```

## Customization

To customize the chatbot position:

```html
<!-- Bottom-right (default) -->
<iframe src="..." style="position: fixed; bottom: 0; right: 0; ..."></iframe>

<!-- Bottom-left -->
<iframe src="..." style="position: fixed; bottom: 0; left: 0; ..."></iframe>

<!-- Specific size and position -->
<iframe src="..." style="position: fixed; bottom: 20px; right: 20px; width: 400px; height: 600px; ..."></iframe>
```

## Troubleshooting

**Problem:** Chatbot button not clickable
**Solution:** The JavaScript in the HTML pages handles pointer events. Make sure the script is included.

**Problem:** Iframe shows white background
**Solution:** Ensure the React app background is transparent (already set in the code).

**Problem:** CORS errors
**Solution:** Make sure both the HTML file and React app are served from compatible origins.

## Development vs Production

**Development (localhost):**
- Use `http://localhost:3000` as iframe src
- Run `npm start` to serve the chatbot

**Production:**
- Build with `npm run build`
- Deploy to your server
- Update iframe src to your production URL

