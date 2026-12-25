# WILDORA — Wildlife Discovery

Premium, responsive wildlife catalogue built with HTML, CSS, Vanilla JavaScript and Vercel Serverless Functions.

## Run locally
1. Install Node.js and Vercel CLI: `npm i -g vercel`
2. In this folder run `npm install` (no third-party runtime packages are required).
3. Copy `.env.example` to `.env.local` and set your Telegram credentials.
4. Run `vercel dev`.

## Telegram setup
1. Create a Telegram bot using BotFather and copy its token.
2. Open a chat with your bot and send `/start`. For a group, add the bot and grant permission to post.
3. Obtain the destination chat ID using a trusted Telegram bot/admin method.
4. In Vercel open your project → Settings → Environment Variables.
5. Add `TELEGRAM_BOT_TOKEN` with the bot token.
6. Add `TELEGRAM_CHAT_ID` with the destination chat ID.
7. Save, then redeploy the project. Never place the token in frontend files or commit `.env.local`.

The order endpoint validates incoming item data and reports success only after Telegram confirms delivery. Contact messages use the same configured destination.

## Deploy with GitHub + Vercel
1. Create a GitHub repository.
2. Upload this project's files to the repository (do not upload `.env.local`).
3. Sign in to Vercel and choose **Add New → Project**.
4. Import the GitHub repository.
5. Add the two Environment Variables described above.
6. Click Deploy. For later changes, push commits to GitHub; Vercel will build a new deployment.

## Images
This package currently uses curated remote image URLs as a starter set. The animal-image ZIP mentioned in the project brief was not attached with the brief, so its images could not be inspected or copied into `assets/images`. When you provide that archive, replace/add local optimized images and update `image` fields in `js/animals.js`. Remote image availability is controlled by the image hosts.

## Important scope notes
- This is an educational wildlife catalogue. It does not offer live animals for sale or facilitate capture/trade.
- The registration form is a front-end demonstration only; it does not create accounts or store passwords. Connect a reputable authentication provider before enabling real accounts.
- Species details are concise educational summaries. Conservation status and lifespan can vary by assessment, geography and source; verify before publishing as authoritative reference data.
- Test Telegram delivery on a Vercel deployment after setting environment variables.
