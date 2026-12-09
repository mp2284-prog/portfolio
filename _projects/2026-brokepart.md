---
layout: project
title: BrokePart
description: Mobile application that identifies a broken or missing component from a photograph and provides repair instructions, replacement-part options, or a printable CAD part (independent project)
technologies:
  - Expo
  - React Native
featured: false
image: /assets/images/brokepart-cover.jpg
imagealt: Disassembled desk fan with its parts laid out in a grid
---

Photo: Kat, via Unsplash.
{: .caption}

| Item | Detail |
|---|---|
| Objective | Allow a non-specialist user to identify a broken or missing component from a photograph and restore the item to working order. |
| Contribution | Product design and application development, built in Expo for iOS and Android. |
| Current stage | First version in development, beginning with the photograph-to-diagnosis workflow. |
{: .summary}

## User flow

1. The user submits a photograph and a short description of the problem.
2. The application identifies the system and the likely broken, faulty, or missing component.
3. Where practical, step-by-step repair instructions are provided.
4. Otherwise, affordable and reliable replacement parts are listed, with the reasoning for each.
5. Where no replacement exists, the user can request a CAD model and a 3D-printed part.
6. Instructions cover fitting the part and returning the item to normal use.

## Design decisions

- Expo (React Native) was chosen so that one codebase supports both iOS and Android.
- The application is designed for non-specialist users, with plain-language instructions and as few steps as possible.

## Next steps

- Complete the photograph-to-diagnosis workflow.
- Test with real broken items and measure diagnostic accuracy.
- Add part sourcing and a request form for custom printed parts.
