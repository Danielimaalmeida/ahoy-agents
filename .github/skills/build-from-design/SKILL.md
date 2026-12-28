---
name: build-from-design
description: Build a UI that looks like its design, from the frame images, the design kit's guide and the frames' node trees. Use when a task or a story has a design (Figma frames, a design spec) and you write or change its UI.
---

# Build UI from a design

The goal is a UI with the same parts in the same places as the frames, built with the design kit. Your task says where
the design's files are and how to read them; this skill says how to work from them. Work in this order: the picture,
then the kit, then the exact values.

## 1. Look at the picture first

Before you write any UI code, open the image of every frame you build and note what its screen holds, top to bottom and
left to right:

- its regions, and what sits beside or under what;
- how the parts are grouped and aligned;
- what stretches, what stays fixed and what scrolls.

Build that layout first. For a frame with no image, take the same notes from the boxes of its node tree.

## 2. Build each part with the design kit

- When the design comes with a guide to the kit (`density.md`), it says which component, input and value gives each
  part of the design. Use that component and variant.
- Never build by hand a part the kit has. That includes the parts nested in a component: its buttons, icons and accents.
- For what the guide does not cover, look at how the repository already uses that component, then at the kit's own
  package.
- Where the design names a token, use the kit's token for it, never the raw value.

## 3. Take the exact values from the node tree

Read the node tree of every frame you build or compare. Take sizes, spacing, colours and texts from it, never by eye.

## 4. Compare before you finish

Open each image again and go through it part by part against what you built. A part in another place, order or grouping
than the image shows is not done.

This look is not a measurement. When your task asks for a design check, do that as well (the `ahoy-design-check` skill).
A claim about how the UI looks that comes only from reading code is not evidence.
