# IQ Plants Companion

A mobile-first NFC companion experience for IQ Plants smart plant gifts.

## Current build

The current frontend is a fresh, plant-first Oliver prototype with:

- A warm ivory and botanical-sage visual system.
- A full-screen, mobile-first Three.js Golden Pothos scene.
- A procedurally modelled terracotta pot, soil, expressive face and individual leaf meshes.
- Touch gestures for leaf reactions and drag-to-rotate exploration.
- A small watering-can control with animated droplets and a happy reaction.
- Gentle idle motion, blinking and optional sound (off by default).

This is an early interactive 3D prototype. The model is procedural, not yet a professionally sculpted Pixar-quality asset. The current build does not yet provide persistent owner profiles, growth tracking or production NFC token handling.

## Preview

GitHub Pages: https://petlinklndia.github.io/IQPlants/

## Important prototype limitations

This is a frontend prototype, not yet a production NFC companion service.

- Growth records, settings and photos are stored locally in the current browser only.
- There is no Supabase connection, owner authentication, private cloud photo storage or cross-device sync yet.
- Unique NFC token resolution, ownership claims, gift-order integration and administrator tooling are not yet implemented.
- The current botanical artwork is a procedural Three.js model. It is not the final professionally sculpted and rigged 3D character.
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

1. The mobile screen is the primary experience; the plant remains the interface.
2. The pot stays fixed while the plant canopy and vines grow.
3. Care guidance is species-specific and never waters by schedule alone.
4. Public visitors cannot access private owner memories or contact details.
5. Animation and sound remain subtle, optional and respectful of reduced-motion preferences.
