# Vision

## Purpose

Create a free, desktop browser-based creative game for children that combines dress-up, character creation, colouring-in, fashion design and makeovers. Provide a playful environment where children can express themselves, experiment with ideas and create characters and outfits that are uniquely their own.

## Product vision

Traditional dress-up games primarily allow players to choose from a collection of finished clothing and accessories. This game should go beyond selection by giving players the freedom to design and personalise the things their characters wear.

Clothing should begin as reusable templates rather than fixed designs. Players should be able to change the colours and patterns of individual garment regions, add decorations and combine their creations with other clothing and accessories. A single garment template should support many different designs.

The experience should feel like an interactive paper doll, colouring book, fashion studio and makeover salon brought together into one creative world. Players should be able to move naturally between these activities, using the same characters and creations throughout.

There is no prescribed way to play, no correct outfit and no requirement to complete an activity. The value of the experience comes from creating, exploring and imagining.

## Intended audience and platform

The game is intended for children, with an emphasis on making independent creative play accessible to younger players.

Desktop and laptop computers running modern web browsers are the primary target platform. The experience should be designed around mouse interaction, with keyboard support where appropriate, and make effective use of the available screen space. Mobile and tablet support are not initial requirements.

Players should be able to access the game directly through a browser without installing a dedicated application, creating an account or purchasing content.

## Creative experience

### Character creation

Players can create and personalise reusable characters by choosing and customising hairstyles, hair colours, skin tones, facial features, eye colours, expressions and decorative details.

### Fashion design

Players can select garment templates and turn them into their own designs. Individual fabric panels, sleeves, collars, trims and other suitable regions can be coloured or patterned independently. Patterns can be personalised through colour, size and orientation, and designs can be further decorated with stickers, decals or freehand drawing.

Custom garments can be saved and reused as part of the player's personal wardrobe without changing the original templates.

### Dress-up

Players can combine clothing, shoes, jewellery and accessories into complete outfits. They can start with individual garments, predefined looks or previously saved creations, and freely modify, mix and match them.

### Hair and makeover

Players can experiment with hairstyles, highlights, hair accessories, makeup, face paint, glitter, nail colours and other decorative elements. These activities should encourage imaginative play rather than suggest that a character's natural appearance needs improvement.

### Photography and presentation

Players can place their characters into different scenes, experiment with poses and decorative elements, and save or export pictures of their finished creations.

### Personal collection

Characters, customised garments, outfits, favourites and pictures can be saved, revisited and modified. Creations should remain useful across different play sessions and creative activities.

## Guiding principles

- **Creativity over competition:** Encourage self-expression without appearance ratings, scores, timers or failure states.
- **Freedom to explore:** Make content available without artificial restrictions, progression gates, purchases or advertisements.
- **Accessible to children:** Use visual navigation, recognisable controls, immediate feedback and minimal reliance on reading.
- **Forgiving interaction:** Make experimentation reversible through undo, redo and reset capabilities.
- **Respect for individuality:** Support diverse characters and styles without prescribing beauty standards or preferred appearances.
- **Privacy by design:** Avoid accounts, tracking and collection of personal information. Keep creations local to the player's device.
- **Non-destructive customisation:** Preserve original templates so players can create multiple independent designs from the same asset.
- **Content-driven growth:** Enable the wardrobe and creative possibilities to expand without requiring changes to core application logic.
- **Free and self-contained play:** Do not depend on paid services or runtime AI to deliver the core experience.

## Technical direction

The game is envisioned as a client-side web application built with React and TypeScript, using native SVG for layered character rendering and editable artwork. A traditional game engine is not required for the intended creative experience.

The underlying design should make character components, clothing templates, patterns and decorations independently reusable and composable. Artwork should be managed as a distinct content catalogue, with consistent alignment, layer ordering and customisable regions. Saved creations should reference their source templates rather than alter them.

The application should operate without a backend, external database or authentication service. Local persistence and offline play are desirable capabilities. The choice of supporting libraries, detailed architecture, asset specifications and implementation approach should be established through subsequent technical design.

Artwork may be sourced from freely licensed collections, generated programmatically or produced with AI-assisted development tools. The chosen approach should enable a consistent artistic style and an expandable asset catalogue, with appropriate licensing and attribution. AI-assisted artwork production is a development activity, not a dependency of the game itself.

## Evolution of the game

The foundational experience is the ability to choose a character, select a garment template, personalise its colours and patterns, see the result on the character and save the creation for later use.

As the game evolves, this foundation should support a richer wardrobe, more extensive character customisation, hair and makeover activities, decorative tools and creative scenes. New activities should extend the existing creative experience rather than require players to start over or abandon their saved creations.

The final artistic direction, character models, asset catalogue, interface design and release scope remain open for further design. The vision establishes the intended experience and direction without prescribing a detailed implementation plan or committing every capability to the first release.

## What success looks like

A child can open the game independently, create a character, design an outfit that did not previously exist, experiment freely, save the result and return to it later. The game continues to offer new creative possibilities as its content grows, without introducing unnecessary complexity, cost or restrictions.
