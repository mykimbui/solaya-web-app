# Solaya Landing Page Design

## Overview

Static mobile-first landing page for Solaya, a 3D object scanning product. Built with SvelteKit, styled with Tailwind CSS, deployed to Cloudflare Pages.

## Tech Stack

- SvelteKit with Cloudflare Pages adapter
- Tailwind CSS
- No auth, no API routes — static only

## Visual Design

### Layout
- Dark charcoal background (~#3a3a3a) covering the full page
- White/light inner container with rounded corners holding all content
- Cards stack vertically on narrow mobile; gallery row appears on wider breakpoints

### Components

**Hero Card ("Object-to-3D")**
- Full-width image card with rounded corners
- Text overlay at bottom-left: title (semi-bold, white) + subtitle (lighter white)
- "Try now" pill button at bottom-right (dark bg, white text)
- Yellow/lime glow border effect

**Showreel Card ("Community Showreel")**
- Same card style as hero
- Title + subtitle overlay at bottom-left
- Yellow/lime glow border effect

**Gallery Row (wider breakpoint only)**
- Two smaller square image tiles side by side
- Rounded corners, no text overlay

**Sign In Button**
- Full-width dark pill button at bottom of content area

### Typography
- Clean sans-serif (system font / Inter)
- White text on image cards
- Dark text on buttons

### Responsive Breakpoints
- Narrow mobile (~375px): Cards stacked, no gallery row
- Wider mobile/tablet (~430px+): Shorter cards, gallery row visible

## Deployment

- GitHub repo: solaya-web-app
- Cloudflare Pages with SvelteKit adapter
