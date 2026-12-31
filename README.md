# CardCollect

A Cubio-connected collectible card game. Players sign in with their existing Cubio username/password; accounts without a valid Cubio account are directed to https://cubioplay.com.

## Game loop
- Ten themed packs are available: Wild Discovery, Volcanic Fury, Frozen Kingdom, Deep Ocean, Slime Party, Mythic Legends, Enchanted Forest, Cosmic Wonders, Safari Trek and Crystal Vault.
- Pack sizes are exactly **10, 15, 20 or 25 cards**. Each pack has its own theme, eligible card pool and CubioCash price.
- Fuse two or more cards to create a variant. Each extra ingredient increases shiny odds (8% base, +9% per extra card, capped at 75%).
- Variants: Classic, Lava, Ice, Slime, Shiny. Shiny cards are worth 5× base value.
- Sell cards for CubioCash, list them in the auction house, or send direct player-to-player card trade offers. Recipients choose one of their cards to swap or decline the offer.

## Firebase
This app uses the Firebase project/database and Storage bucket configured in `firebase-applet-config.json`, matching Cubio's current public client configuration. CardCollect stores its own game data under `cardcollectPlayers` and `cardcollectListings`; it does not write to Cubio's profile or wallet documents.

**Deployment requirement:** Firestore rules must explicitly permit authenticated/verified Cubio account access to the CardCollect collections and enforce ownership, balances, listing state and transaction integrity. The client currently uses the existing Cubio custom account record format and SHA-256 password hash convention for compatibility. A public Firebase config is not a security boundary. For production-grade anti-cheat, move pack rolls, fusion, sales and auction settlement into trusted Cloud Functions/Cloud Run endpoints and never trust client-submitted cash or card values.

## Run
```bash
npm install
npm run dev
```
