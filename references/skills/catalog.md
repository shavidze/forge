# Skills Catalog

10 skills that Forge can recommend and generate based on detected technologies.

Each entry includes the skill name, trigger condition, and the content template for the generated `SKILL.md`.

---

## 1. explain-code

**Trigger:** Always available (universal)
**Description:** Explain code with visual ASCII diagrams, step-by-step walkthrough, and gotcha highlights

### Generated SKILL.md

```markdown
# Explain Code

## Trigger
Use when the user asks "how does this work?", "explain this code", or wants to understand a piece of code.

## Process
1. Read the code the user points to
2. Identify the main concept and supporting details
3. Create an ASCII diagram showing data flow or component relationships
4. Walk through the code step by step
5. Highlight gotchas, edge cases, or non-obvious behavior

## Output Format
### Overview
One-paragraph summary of what the code does and why.

### Diagram
ASCII art showing the flow or structure.

### Step-by-Step
Numbered walkthrough of the code, explaining each significant line or block.

### Gotchas
Bullet list of non-obvious behaviors, potential bugs, or things to watch out for.
```

---

## 2. tailwind-v4

**Trigger:** Tailwind CSS v4 detected (`@theme` in CSS or tailwindcss@4 in dependencies)
**Description:** Tailwind CSS v4 patterns with CSS-first configuration and design tokens

### Generated SKILL.md

```markdown
# Tailwind CSS v4

## Trigger
Use when styling components, working with colors/spacing/typography, or applying design tokens.

## Key Differences from v3
- **CSS-first config** — no `tailwind.config.js`, use `@theme` in CSS
- **Native CSS nesting** — no need for PostCSS nesting plugin
- **Color opacity** — use `bg-primary/50` syntax
- **Container queries** — `@container` support built-in
- **`@theme` block** — define all tokens in CSS

## Token Pattern
```css
@theme {
  --color-primary: #f97316;
  --color-surface: #141416;
  --color-border: #23232a;
  --color-text: #e4e4e7;
  --color-text-muted: #71717a;
  --font-sans: 'Inter', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

These automatically become Tailwind utilities: `text-primary`, `bg-surface`, `font-sans`, etc.

## Rules
- Define all design values in `@theme`
- Use utility classes, not `@apply`
- Use `cn()` helper for conditional classes
- Mobile-first responsive: `sm:`, `md:`, `lg:`, `xl:`
```

---

## 3. sanity-cms

**Trigger:** `@sanity` or `sanity` in dependencies
**Description:** Sanity CMS schema patterns, GROQ queries, image pipeline, and bilingual fields

### Generated SKILL.md

```markdown
# Sanity CMS

## Trigger
Use for any Sanity-related work — schemas, queries, image handling, studio config.

## Schema Pattern
```typescript
import { defineType, defineField } from "sanity";

export const project = defineType({
  name: "project",
  title: "Project",
  type: "document",
  fields: [
    defineField({ name: "title_en", title: "Title (EN)", type: "string" }),
    defineField({ name: "title_ka", title: "Title (KA)", type: "string" }),
    defineField({ name: "slug", title: "Slug", type: "slug", options: { source: "title_en" } }),
    defineField({ name: "image", title: "Image", type: "image", options: { hotspot: true } }),
    defineField({ name: "body_en", title: "Body (EN)", type: "array", of: [{ type: "block" }] }),
    defineField({ name: "body_ka", title: "Body (KA)", type: "array", of: [{ type: "block" }] }),
  ],
});
```

## GROQ Query Pattern
```groq
*[_type == "project" && defined(slug.current)] | order(publishedAt desc) {
  _id,
  "title": title_{{LOCALE}},
  "slug": slug.current,
  "image": image.asset->url,
  "body": body_{{LOCALE}}
}
```

## Image Pipeline
```typescript
import imageUrlBuilder from "@sanity/image-url";
const builder = imageUrlBuilder(client);
export const urlFor = (source) => builder.image(source);
// Usage: urlFor(image).width(800).height(600).format("webp").url()
```
```

---

## 4. optimize-image

**Trigger:** Image-heavy projects (Portfolio, E-Commerce)
**Description:** Image optimization patterns — formats, sizing, lazy loading, blur placeholders

### Generated SKILL.md

```markdown
# Image Optimization

## Trigger
Use when working with images — adding new images, optimizing existing ones, building galleries.

## Formats
- **WebP** — default for photos, 25-35% smaller than JPEG
- **AVIF** — next-gen, 50% smaller, but slower to encode
- **SVG** — icons and logos only
- **PNG** — only when transparency is required and SVG won't work

## Next.js Image Pattern
```tsx
import Image from "next/image";

<Image
  src={urlFor(image).width(800).format("webp").url()}
  alt={alt}
  width={800}
  height={600}
  placeholder="blur"
  blurDataURL={lqip}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  loading="lazy"
/>
```

## Rules
- ALWAYS provide `alt` text
- ALWAYS set explicit `width` and `height` (or use `fill`)
- ALWAYS use `sizes` attribute for responsive images
- ALWAYS lazy-load below-fold images
- Use `priority` only for above-fold hero images
- Generate blur placeholders (LQIP) for better perceived performance
```

---

## 5. web-audio-api

**Trigger:** Web Audio API usage detected or audio-related features
**Description:** Web Audio API patterns for audio playback, mixing, and visualization

### Generated SKILL.md

```markdown
# Web Audio API

## Trigger
Use when working on audio playback, mixing, volume control, or waveform generation.

## Audio Context Pattern
```typescript
let audioContext: AudioContext | null = null;

export function getAudioContext(): AudioContext {
  if (!audioContext) {
    audioContext = new AudioContext();
  }
  return audioContext;
}
```

## Stem Playback Pattern
```typescript
interface Stem {
  name: string;
  buffer: AudioBuffer;
  gainNode: GainNode;
  source: AudioBufferSourceNode | null;
}

function playStem(stem: Stem, startTime: number): void {
  const ctx = getAudioContext();
  const source = ctx.createBufferSource();
  source.buffer = stem.buffer;
  source.connect(stem.gainNode);
  stem.gainNode.connect(ctx.destination);
  source.start(0, startTime);
  stem.source = source;
}
```

## Rules
- ALWAYS resume AudioContext on user gesture (browser policy)
- ALWAYS clean up sources on stop/unmount
- Use GainNode for volume control (not source.volume)
- Decode audio in a Web Worker for large files
```

---

## 6. wavesurfer-js

**Trigger:** `wavesurfer.js` in dependencies
**Description:** WaveSurfer.js v7 waveform visualization with regions plugin

### Generated SKILL.md

```markdown
# WaveSurfer.js

## Trigger
Use when working on waveform display, audio visualization, or trim/region features.

## Setup Pattern
```typescript
import WaveSurfer from "wavesurfer.js";
import RegionsPlugin from "wavesurfer.js/dist/plugins/regions.js";

const ws = WaveSurfer.create({
  container: containerRef,
  waveColor: "#71717a",
  progressColor: "#f97316",
  cursorColor: "#e4e4e7",
  height: 80,
  barWidth: 2,
  barGap: 1,
  barRadius: 2,
  normalize: true,
});

const regions = ws.registerPlugin(RegionsPlugin.create());
```

## Region (Trim) Pattern
```typescript
const region = regions.addRegion({
  start: 10,
  end: 30,
  color: "rgba(249, 115, 22, 0.2)",
  drag: true,
  resize: true,
});

region.on("update-end", () => {
  console.log(`Trim: ${region.start}s to ${region.end}s`);
});
```
```

---

## 7. firebase-auth

**Trigger:** `firebase` in dependencies
**Description:** Google Sign-In integration with Firebase for authentication

### Generated SKILL.md

```markdown
# Firebase Auth

## Trigger
Use when working on authentication, login flow, social auth, or token management.

## Setup
```typescript
import { initializeApp } from "firebase/app";
import { getAuth, GoogleAuthProvider, signInWithPopup } from "firebase/auth";

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const provider = new GoogleAuthProvider();
```

## Google Sign-In
```typescript
async function signInWithGoogle(): Promise<User> {
  const result = await signInWithPopup(auth, provider);
  return result.user;
}
```

## Auth State Listener
```typescript
import { onAuthStateChanged } from "firebase/auth";

onAuthStateChanged(auth, (user) => {
  if (user) {
    // User signed in
  } else {
    // User signed out
  }
});
```

## Token for API Calls
```typescript
const token = await auth.currentUser?.getIdToken();
fetch("/api/data", { headers: { Authorization: `Bearer ${token}` } });
```
```

---

## 8. ga4-analytics

**Trigger:** `@google-analytics` or `gtag` in code, or analytics in project scope
**Description:** Google Analytics 4 event tracking — page views, e-commerce events, custom events

### Generated SKILL.md

```markdown
# GA4 Analytics

## Trigger
Use when implementing analytics, tracking user actions, or adding conversion tracking.

## Setup (Next.js)
```tsx
// app/layout.tsx
import Script from "next/script";

<Script src={`https://www.googletagmanager.com/gtag/js?id=${GA_ID}`} strategy="afterInteractive" />
<Script id="gtag-init" strategy="afterInteractive">
  {`window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', '${GA_ID}');`}
</Script>
```

## Event Tracking
```typescript
export function trackEvent(action: string, params?: Record<string, string | number>): void {
  if (typeof window !== "undefined" && window.gtag) {
    window.gtag("event", action, params);
  }
}

// Usage
trackEvent("view_project", { project_name: "Forge" });
trackEvent("click_cta", { cta_text: "Get Started" });
```

## E-Commerce Events
```typescript
trackEvent("view_item", { currency: "USD", value: 29.99, items: [{ item_id: "SKU_123" }] });
trackEvent("add_to_cart", { currency: "USD", value: 29.99, items: [{ item_id: "SKU_123" }] });
trackEvent("purchase", { transaction_id: "T_123", value: 29.99, currency: "USD" });
```
```

---

## 9. facebook-pixel

**Trigger:** Facebook/Meta Pixel in code or marketing requirements
**Description:** Facebook Pixel for conversion tracking and retargeting

### Generated SKILL.md

```markdown
# Facebook Pixel

## Trigger
Use when implementing Facebook tracking, ad conversion, or marketing pixel integration.

## Setup
```tsx
// app/layout.tsx
<Script id="fb-pixel" strategy="afterInteractive">
  {`!function(f,b,e,v,n,t,s)
    {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
    n.callMethod.apply(n,arguments):n.queue.push(arguments)};
    if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
    n.queue=[];t=b.createElement(e);t.async=!0;
    t.src=v;s=b.getElementsByTagName(e)[0];
    s.parentNode.insertBefore(t,s)}(window, document,'script',
    'https://connect.facebook.net/en_US/fbevents.js');
    fbq('init', '${PIXEL_ID}');
    fbq('track', 'PageView');`}
</Script>
```

## Standard Events
```typescript
export function fbTrack(event: string, params?: Record<string, unknown>): void {
  if (typeof window !== "undefined" && window.fbq) {
    window.fbq("track", event, params);
  }
}

fbTrack("ViewContent", { content_name: "Product A", value: 29.99, currency: "USD" });
fbTrack("AddToCart", { content_ids: ["SKU_123"], value: 29.99, currency: "USD" });
fbTrack("Purchase", { value: 29.99, currency: "USD" });
fbTrack("Lead");
fbTrack("Contact");
```
```

---

## 10. (Reserved) Additional Skills

The skills catalog is extensible. New skills can be added for:
- **remix-framework** — Remix SSR patterns, loaders, actions
- **indexeddb-cache** — Client-side caching with IndexedDB
- **ffmpeg-wasm** — Client-side audio/video processing
- **stripe-payments** — Stripe integration patterns
- **signalr** — Real-time communication with SignalR
