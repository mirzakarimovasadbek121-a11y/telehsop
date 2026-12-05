# Teleshop
Responsive storefront demo built with HTML, CSS, JavaScript and a Vercel serverless Telegram order endpoint.

## Run locally
Install Vercel CLI and run `vercel dev`. Static preview with a local server is possible, but the Telegram API route requires Vercel Functions.

## Telegram + Vercel
1. Create a bot using [@BotFather](https://t.me/BotFather).
2. Get the administrator chat ID and start the bot from the administrator account.
3. Push this project to GitHub and import it at https://vercel.com/new.
4. Vercel Project → Settings → Environment Variables: add `BOT_TOKEN` and `CHAT_ID`.
5. Redeploy the project and place a test order.
6. Never commit real tokens or `.env` files to GitHub.

## Notes before production
- The catalogue contains 285 purchasable entries based on model/storage combinations, not 285 verified unique phone models.
- Current product cards use a generic smartphone photo. Replace `image` URLs in `js/products.js` with licensed, model-matching images before launch.
- Account modal is demo-only and stores a local display profile; it is not secure authentication.
- For production, move catalogue prices and stock to a trusted server/database and validate product IDs and prices server-side. Add rate limiting and bot protection.
