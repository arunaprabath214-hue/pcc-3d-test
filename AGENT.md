# PCC 3D Digital Experience | Agent Guide

## Product
Build and maintain the public-facing Pure Custom Creation (PCC) landing page as a premium interactive 3D brand experience for customized drinking water. This is a marketing website, not the PCC Workspace POS.

## Visual source of truth
Use the five supplied reference screenshots:
1. Home: fantasy botanical water garden, floating clear bottle, luminous iridescent orbit, bubbles, dark teal atmosphere, white/lime typography.
2. Label customization: oversized bottle with a white branded label, label-focused composition and brand attribute cues.
3. Cap customization: clear bottle with selectable white, black, blue, red, green and custom cap colours.
4. Process: Design Your Label -> Print Labels -> Fill & Label -> Deliver to You.
5. Real experience: premium café/hospitality moment showing branded water as part of customer service.

## Design principles
- Full-viewport cinematic compositions; dark teal, ocean blue, botanical green, soft white and electric lime.
- Photographic lighting language: bloom, reflections, translucent materials, depth, atmospheric haze and floating particles.
- Manrope display typography, DM Sans interface/body.
- Keep navigation premium and quiet; maintain a clear quote conversion path.
- Responsive from mobile through wide desktop. Never replace this direction with a generic SaaS template.

## 3D implementation
- React Three Fiber + Three.js for the interactive bottle scene.
- Bottle should remain recognizably transparent PET with shoulder, neck, cap, base and label.
- Label brand text and cap colour are interactive state.
- Keep rendering performant with capped DPR, reusable geometries/materials and reduced-motion support.
- Add graceful fallback if WebGL is unavailable; do not block the rest of the page.

## Functional requirements
- Navigation and five slide controls navigate the story beats.
- Cap selector updates the 3D cap colour.
- Label customization updates brand text on the 3D bottle.
- Quote form validates required fields and prepares a WhatsApp enquiry.
- Do not invent a PCC phone number; configure the destination when supplied.
- All controls need accessible labels, visible focus, keyboard operation and mobile usability.

## Business accuracy
PCC coordinates customized drinking water supply: bottle/cap sourcing, label design/printing, filling/label application and delivery. Do not claim PCC owns a water factory, holds certifications, or offers unsupported bottle sizes, prices, minimum quantities or eco claims.

## Engineering
- Stack: Vite, React, React Three Fiber, Drei, Three.js and Lucide.
- Commands: npm install, npm run dev, npm run build.
- Keep 3D scene logic in src/components/BottleScene.jsx and responsive styling in src/styles.css.
- No secrets, API keys or customer data in source control.
- Verify desktop/mobile, WebGL fallback, form validation, slide controls, cap selector, label preview and production build.

## Remaining production work
- Replace procedural garden placeholders with authored high-quality botanical environment assets and physically convincing water/reflection shaders.
- Create the hospitality experience scene with licensed/original visual assets.
- Configure a real WhatsApp destination supplied by PCC.
- Add WebGL fallback and automated browser tests.
- Optimize 3D assets, textures and loading for mobile devices.