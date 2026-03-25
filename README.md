# Mobile App Taxonomy (Product + Intent)

A taxonomy of mobile app UI screens based on app categories and user intent.

## Overview

This repository organizes mobile application UI patterns into a structured taxonomy along two dimensions:

1. Product type (category/domain)
2. User intent (task context represented by UI screens)

It is built for designers, researchers, and product teams who need a repeatable method for analyzing how app type influences UX flows and feature assignments.

## Who should use this

- UX researchers conducting competitive analyses
- Product designers validating onboarding and retention patterns
- Design systems teams mapping reusable pace-aligned patterns
- MBA/Product Management teams reviewing market positioning vs. interaction intent

## Project structure

- `index.html` — Taxonomy visualizer and navigation
- `styles.css` — Presentation styles for UI and taxonomy cards
- `script.js` — Interactive display behavior and filtering
- `screens/` — App screenshot examples grouped by category

`/screens` categories include:
- `E-Commerce`
- `Finance-Banking`
- `FoodDelivery`
- `Health-Fitness`
- `Maps-Navigation`
- `News-Publishing`
- `Productivity`
- `SocialMedia`
- `StreamingMedia`
- `Travel-Booking`

## Taxonomy model

### Product categories
Examples in this dataset:
- Social media / messaging
- E-commerce / marketplace / food delivery
- Streaming / publishing
- Finance / banking
- Productivity / tools
- Navigation / travel

### Intent categories
Screen-level intent tags include:
- Onboarding
- Configure / Setup
- Browse
- Search
- Discover / Recommendation
- Detail / View
- Create / Edit
- Interact
- Transact
- Monitor / Status Feedback

## How to use

1. Open `index.html` in a browser.
2. Choose a product category or a target user intent mode.
3. Review grouped screen examples under `/screens/<category>/`.
4. Map each screen to primary intent (if ambiguous, use primary user goal).
5. Capture insights in your own report by noting recurring patterns and divergence.

## Adding new examples

1. Add screenshot files under its relevant category folder in `/screens/`.
2. Update `index.html` or `script.js` if new category is added.
3. Maintain consistent naming and apply the intent labels in metadata or notes.

## Research context

Taxonomy coverage reflects UX research principles:
- Stable mental models by category (Nielsen Norman Group)
- Common onboarding/interaction flows (Apple HIG, Google Material)
- Intent-driven information seeking (search vs browse vs discover)

## Contribution

- Fork the repo
- Add screenshot assets in the right folder
- Submit PR with intent category rationale and source references

## License

MIT License (if applicable, or specify license text here).
