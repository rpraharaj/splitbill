# SettleUp · SplitBill

SettleUp records shared expenses, calculates balances, and suggests who should pay whom. The checked-in configuration stores groups, members, expenses, and settings in your browser’s local storage.

## Run locally

Install a current Node.js LTS release, then run:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The dev script bundles the TypeScript entry point with esbuild and starts a local server. This configuration requires no Gemini API key or sign-in. Some interface and PDF export assets load from CDNs, so keep an internet connection for the first load. Continue using the same browser and origin to see your saved data.

## Try a sample settlement

1. Create a group with Alex, Sam, and Jordan.
2. Add a $60 expense paid by Alex and split it equally among all three members.
3. Check the balances. Sam and Jordan each owe Alex $20.

Clear the site’s browser data or use a different browser profile to start with an empty workspace. Clearing site data removes your saved entries.
