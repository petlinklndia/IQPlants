# IQ Plants Companion

A mobile-first NFC companion experience for IQ Plants smart plant gifts.

## Current build

The current frontend is a fresh, plant-first Oliver prototype with:

- A warm ivory and botanical-sage visual system.
- A Golden Pothos scene with subtle expressions on the terracotta pot.
- Individual touch-responsive leaves and restrained motion.
- Contextual quick actions instead of a permanent dashboard.
- Species-specific starter care guidance for Golden Pothos.
- Soil-check and watering-log interactions.
- Five owner-confirmed visual growth stages.
- A local growth-memory journal with photo compression.
- Contextual, curated conversations with Oliver.
- Optional sound, off by default.
- Local browser persistence for preview purposes.

## Preview

GitHub Pages: https://petlinklndia.github.io/IQPlants/

## Important prototype limitations

This is a frontend prototype, not yet a production NFC companion service.

- Growth records, settings and photos are stored locally in the current browser only.
- There is no Supabase connection, owner authentication, private cloud photo storage or cross-device sync yet.
- Unique NFC token resolution, ownership claims, gift-order integration and administrator tooling are not yet implemented.
- The current botanical artwork is an SVG prototype. It is not the final photorealistic 3D plant asset.
- Curated Oliver responses are used; there is no AI service connected.
- Do not use the current public preview to store sensitive personal information.

## Planned production architecture

- Shopify: storefront, products, checkout and gift options.
- Companion frontend: React + TypeScript, with accessible mobile-first interactions.
- Supabase: PostgreSQL, Auth, Storage, Row Level Security and Edge Functions.
- NFC: unique, random, revocable token per physical plant.
- Owner access: authenticated claim flow; the NFC token itself is not owner authentication.
- AI: optional server-side integration after the core experience is stable.

## Development principles

1. The plant remains the primary interface.
2. The pot stays fixed while the plant canopy and vines grow.
3. Care guidance is species-specific and never waters by schedule alone.
4. Public visitors cannot access private owner memories or contact details.
5. Animation and sound remain subtle, optional and respectful of reduced-motion preferences.
