# PRD: Personalized Cold Email Generator
**Version:** 1.0  
**Author:** MBA Coding Assignment  
**Status:** Ready for Implementation  

---

## 1. Goal

Build a single-page web app that takes a user's pitch context and a target person's background, then returns three distinct, AI-generated cold email variants — each with a different tone and strategic angle. The app should feel like a polished, real product: fast, opinionated in its design, and genuinely useful for anyone doing outbound networking, sales, or recruiting.

---

## 2. User Persona

**Primary User: The Networker / Outbound Sender**
- MBA student, early-career professional, founder, or sales rep
- Knows what they want to ask for but struggles to write emails that don't sound generic or desperate
- Has some info about the recipient (LinkedIn bio, mutual context) but doesn't know how to make it land
- Wants 2–3 options to pick from — not one prescriptive answer
- Will use this on desktop; mobile is nice to have but not critical

**What they care about:**
- Speed (under 10 seconds to output)
- Quality that sounds human, not GPT-template
- Variety in approach — not just tone-shifted versions of the same email
- Easy copy-paste into their email client

---

## 3. Functional Requirements

### 3.1 Input Form
| Field | Type | Required | Notes |
|---|---|---|---|
| Target Person's Background | Textarea | Yes | LinkedIn bio, role, company, any relevant context |
| Sender's Context & Ask | Textarea | Yes | Who the sender is, what they're asking for |
| Goal / Occasion | Select dropdown | No | e.g., Job referral, Intro call, Partnership, Investor meeting, Mentorship, Other |
| Additional Context | Textarea | No | Shared alma mater, mutual connection, recent news hook, etc. |

- "Generate" CTA button — primary action, full-width or prominent
- Light inline validation: both required fields must be non-empty before generation
- Character count hint on the background textarea (ideal: 100–500 chars)

### 3.2 Generation
- On "Generate" click: call Claude API with a structured prompt (see Section 7)
- Show a loading state with skeleton cards or animated placeholder while awaiting response
- Target response time: under 8 seconds
- Model: `claude-sonnet-4-20250514`

### 3.3 Output: Three Email Variant Cards
Each card contains:
- **Tone badge** (color-coded label): e.g., "Direct & Confident", "Warm & Curious", "Mutual Value"
- **Strategy label** (1 sentence, italicized): explains the angle, e.g., *"Leads with shared professional context and makes a single, clear ask."*
- **Subject line** (bold, clearly labeled)
- **Email body** (full text, readable line length ~65 chars)
- **Copy Email button**: copies subject + body to clipboard with a brief "Copied!" confirmation state
- **Regenerate button** (per card): re-calls the API for that specific variant's tone only, replacing just that card's content

### 3.4 Per-Card Regenerate
- Each card has its own "↺ Regenerate" button
- Clicking it shows a loading spinner on that card only
- Calls the API with the same inputs but instructs it to produce only that one variant's tone
- Replaces the card content in place; other cards remain unchanged

### 3.5 Visual Differentiation Between Cards
Each card must be visually distinct, not just labeled differently:
- **Card 1 – Direct & Confident**: Accent color: deep navy or slate blue. Badge style: solid fill.
- **Card 2 – Warm & Curious**: Accent color: amber or warm terracotta. Badge style: soft/muted.
- **Card 3 – Mutual Value**: Accent color: emerald or sage green. Badge style: outlined/subtle.
- Each card uses its accent color on the left border, badge, and copy/regenerate button hover state.

### 3.6 No Backend Required
- All logic runs in the browser
- API key entered by user in a small settings panel or hardcoded during demo
- No server, no database, no auth

---

## 4. UI/UX Description

### 4.1 Overall Aesthetic Direction
**"Editorial Utility"** — the app looks like a premium SaaS tool, not a hackathon demo. Think: clean typographic hierarchy, generous whitespace, subtle depth through shadow and layering, one bold accent color with muted supporting tones. Dark-mode preferred (deep charcoal background, off-white text, vivid card accents).

**Typography:** Use `DM Serif Display` or `Playfair Display` for the headline, `DM Sans` or `Sora` for body/UI text. Avoid Inter, Roboto, Arial.

**Color palette:**
- Background: `#0f0f13` (near-black)
- Surface/card: `#1a1a22`
- Border: `#2c2c38`
- Text primary: `#f0eee8` (warm white)
- Text secondary: `#8a8899`
- Card 1 accent: `#3b6fd4` (navy blue)
- Card 2 accent: `#d97b3a` (amber)
- Card 3 accent: `#3daa7a` (emerald)

**Layout:** Single column input section (centered, max-width 680px), followed by a 3-column card grid (max-width 1200px) that collapses to single column on mobile.

---

### 4.2 Screen: Input State (Before Generation)

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ✉  ColdCraft                          [API Key ⚙]            │
│   ─────────────────────────────────────────────────────────     │
│                                                                 │
│   Write emails that actually get replies.                       │
│                                                                 │
│   ┌──────────────────────────────────────────────────────┐     │
│   │ Target person's background *                          │     │
│   │ (LinkedIn bio, role, company, context...)            │     │
│   │                                                      │     │
│   └──────────────────────────────────────────────────────┘     │
│                                                                 │
│   ┌──────────────────────────────────────────────────────┐     │
│   │ Your context & what you're asking for *              │     │
│   │ (Who you are, what you want from this email)         │     │
│   │                                                      │     │
│   └──────────────────────────────────────────────────────┘     │
│                                                                 │
│   Goal (optional)          Additional context (optional)        │
│   [Intro call ▾]           [e.g., shared alma mater...]        │
│                                                                 │
│   ┌──────────────────────────────────────────────────────┐     │
│   │               Generate 3 Variants  →                 │     │
│   └──────────────────────────────────────────────────────┘     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

- Minimal header: app name + optional settings icon (for API key entry)
- Tagline: "Write emails that actually get replies."
- Form fields use subtle bordered inputs with floating labels or clear placeholder text
- Generate button: full-width, accent color fill, clear arrow/icon to indicate action

---

### 4.3 Screen: Loading State

- The 3-card grid area appears immediately with skeleton/shimmer cards in each position
- Each skeleton card shows:
  - Animated shimmer bar where the tone badge will be
  - Two shorter shimmer bars (subject line area)
  - Several shimmer lines (body area)
- Optionally: a subtle progress message rotates: "Reading the room…" → "Crafting your angles…" → "Almost ready…"
- The Generate button becomes disabled and shows a spinner

---

### 4.4 Screen: Output State (Cards Visible)

```
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ 🔵 Direct &      │  │ 🟠 Warm &        │  │ 🟢 Mutual Value  │
│    Confident     │  │    Curious       │  │                  │
│                  │  │                  │  │                  │
│ Strategy:        │  │ Strategy:        │  │ Strategy:        │
│ "Leads with..."  │  │ "Opens with..."  │  │ "Anchors on..."  │
│ ─────────────    │  │ ─────────────    │  │ ─────────────    │
│ Subject:         │  │ Subject:         │  │ Subject:         │
│ [subject line]   │  │ [subject line]   │  │ [subject line]   │
│                  │  │                  │  │                  │
│ [email body      │  │ [email body      │  │ [email body      │
│  full text...]   │  │  full text...]   │  │  full text...]   │
│                  │  │                  │  │                  │
│ [Copy] [↺ Regen] │  │ [Copy] [↺ Regen] │  │ [Copy] [↺ Regen] │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

- Each card has a 3px left border in its accent color
- Tone badge uses a colored pill/chip
- Strategy label in secondary text color, italic, below the badge
- Divider between strategy and email content
- Subject line labeled "Subject:" in secondary color, email text below
- Two buttons at the bottom: "Copy Email" (copies subject + body) and "↺ Regenerate"
- On Copy click: button text flashes "Copied ✓" for 1.5 seconds then reverts
- On Regenerate click: that card enters loading state (skeleton shimmer), others remain unchanged
- Input form remains visible above (collapsed or scrolled to) — user can edit and regenerate all

---

### 4.5 API Key Settings Panel
- Small gear icon in top-right corner
- Clicking opens an inline dropdown or modal with a single input: "Anthropic API Key"
- Key is stored in `sessionStorage` (not localStorage, for security)
- If no key present and user clicks Generate: show inline error "Add your API key in settings (⚙)"

---

## 5. API Prompt Design

### 5.1 System Prompt

```
You are an expert cold email copywriter who has helped founders, executives, and job seekers get responses from people they deeply admire. You understand what makes cold emails actually work: specificity, a clear ask, brevity, and genuine human voice.

Your job is to write 3 cold email variants for the user. Each variant must take a fundamentally different strategic angle — not just a tonal tweak of the same structure.

**The 3 variants you must write:**

1. **Direct & Confident** — Gets to the point within the first sentence. Respects the recipient's time. No flattery, no hedging. Concise and assured. Subtext: "I know what I want and I think it's worth your 15 minutes."

2. **Warm & Curious** — Opens with genuine curiosity about the recipient's work or a real observation. Builds a human moment before making the ask. Never sycophantic. Feels like it's from a real person, not a template. Subtext: "I actually paid attention to who you are."

3. **Mutual Value** — Frames the ask as a two-way exchange. What does the sender bring to the table? What's in it for the recipient? May reference shared context, mutual network, or complementary goals. Subtext: "This isn't charity — there's something here for both of us."

**Hard rules:**
- Each email must be 100–180 words max (body only, not subject)
- Subject lines must be under 10 words — no clickbait, no all-caps
- No generic openers: never start with "I hope this email finds you well", "My name is", "I came across your profile", or "I wanted to reach out"
- Each email must reference something specific from the target's background — no generic praise
- First person, active voice, natural sentence rhythm
- Do not use em-dashes excessively
- No bullet points inside the email body

**Output format (strict JSON):**
Return a JSON array with exactly 3 objects. No markdown fences, no preamble, no explanation outside the JSON. Schema:

[
  {
    "tone": "Direct & Confident",
    "accentColor": "blue",
    "strategy": "One sentence explaining the strategic angle of this email.",
    "subject": "Subject line here",
    "body": "Full email body here, plain text, line breaks as \\n"
  },
  {
    "tone": "Warm & Curious",
    "accentColor": "amber",
    "strategy": "...",
    "subject": "...",
    "body": "..."
  },
  {
    "tone": "Mutual Value",
    "accentColor": "green",
    "strategy": "...",
    "subject": "...",
    "body": "..."
  }
]
```

---

### 5.2 User Prompt Template

```javascript
const userPrompt = `
Here is the context for the cold email:

**Target person's background:**
${targetBackground}

**Sender's context and ask:**
${senderContext}

**Goal / occasion:** ${goal || "Not specified"}

**Additional context:** ${additionalContext || "None provided"}

Write 3 cold email variants following the system instructions exactly. Return only valid JSON.
`.trim();
```

---

### 5.3 Per-Card Regenerate Prompt

When regenerating a single card, use the same system prompt but modify the user prompt:

```javascript
const regeneratePrompt = `
Here is the context for the cold email:

**Target person's background:**
${targetBackground}

**Sender's context and ask:**
${senderContext}

**Goal / occasion:** ${goal || "Not specified"}

**Additional context:** ${additionalContext || "None provided"}

Write ONLY the "${toneLabel}" variant. Return a JSON array with exactly 1 object using the same schema as before.
`.trim();
```

---

### 5.4 API Call Implementation

```javascript
const generateEmails = async (inputs) => {
  const response = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
      "anthropic-version": "2023-06-01",
      "anthropic-dangerous-direct-browser-access": "true"
    },
    body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
      max_tokens: 1500,
      system: SYSTEM_PROMPT,
      messages: [{ role: "user", content: buildUserPrompt(inputs) }]
    })
  });

  const data = await response.json();
  const text = data.content[0].text;
  return JSON.parse(text); // returns array of 3 email objects
};
```

**Important header:** `"anthropic-dangerous-direct-browser-access": "true"` is required for browser-based API calls to the Anthropic API.

---

## 6. Edge Cases & Error Handling

| Scenario | Behavior |
|---|---|
| Missing API key | Inline error below Generate button: "Add your API key in settings (⚙)" |
| Required fields empty | Inline field-level error: "Required" below each empty field |
| API returns malformed JSON | Show error card: "Something went wrong. Try regenerating." with a retry button |
| API rate limit / 429 | Show toast: "Rate limit hit — wait a moment and try again" |
| Network error | Show toast: "Connection error — check your internet and API key" |
| API key invalid / 401 | Show toast: "Invalid API key — check your settings" |
| Response too short / incomplete | Detect missing fields in JSON; show partial card with "Incomplete response" and regenerate button |
| User clicks Generate mid-generation | Ignore or disable the button during active generation |
| Very long input (>2000 chars) | Show character count warning; still allow submission |
| Regenerate while another regeneration in progress | Disable all regenerate buttons during any active call |

---

## 7. Out of Scope

The following are explicitly not included in v1:

- User authentication or accounts
- Email history / saving past generations
- Direct email sending (no mailto: integration needed)
- A/B test analytics or open rate tracking
- Mobile app
- Team / multi-user features
- Tone customization beyond the 3 defined variants
- Fine-tuned or domain-specific model
- Dark/light mode toggle (default to dark)
- Internationalization / non-English emails
- Integration with LinkedIn API to auto-pull bios
- Backend server or database

---

## 8. Implementation Notes for Claude Code

### File Structure
Build as a **single `index.html` file** with embedded CSS and JavaScript (or a single-file React app using CDN imports). No build step, no Node.js server.

### Required CDN Libraries (if HTML approach)
- No external UI frameworks needed — pure CSS
- Optional: `Marked.js` if you want to render any markdown in responses (not necessary)

### State Management (if React)
- `formState`: { targetBackground, senderContext, goal, additionalContext }
- `emails`: array of 3 email objects (or null before generation)
- `loading`: boolean for full generation
- `cardLoading`: array of 3 booleans for per-card regenerate
- `apiKey`: string from sessionStorage
- `copyState`: array of 3 booleans for copy button feedback
- `error`: string or null

### Animation Requirements
- Card entrance: stagger-fade each card in with 100ms delay between them
- Skeleton shimmer: CSS keyframe animation on loading state
- Copy button: color flash on success (green checkmark briefly)
- Generate button: disabled + spinner during loading

### Fonts to Load (Google Fonts)
```html
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Sora:wght@300;400;500;600&display=swap" rel="stylesheet">
```
- Headlines / app name: `DM Serif Display`
- All UI text: `Sora`

### CSS Variables to Define
```css
:root {
  --bg: #0f0f13;
  --surface: #1a1a22;
  --border: #2c2c38;
  --text: #f0eee8;
  --text-secondary: #8a8899;
  --accent-blue: #3b6fd4;
  --accent-amber: #d97b3a;
  --accent-green: #3daa7a;
  --radius: 12px;
  --shadow: 0 4px 24px rgba(0,0,0,0.4);
}
```

### Copy Button Behavior
```javascript
const copyEmail = (index) => {
  const email = emails[index];
  const text = `Subject: ${email.subject}\n\n${email.body}`;
  navigator.clipboard.writeText(text);
  // Set copyState[index] = true, reset after 1500ms
};
```

---

## 9. Success Criteria

The app is complete and demo-ready when:
- [ ] Form accepts all 4 inputs and validates required fields
- [ ] Generate button calls the Claude API and returns 3 parsed email objects
- [ ] 3 cards render with correct content, visually distinct accent colors
- [ ] Each card shows: tone badge, strategy label, subject line, body
- [ ] Copy button works and shows confirmation state
- [ ] Per-card Regenerate works independently without affecting other cards
- [ ] Loading states (skeleton + spinner) show during all async operations
- [ ] Error states display for API failures, invalid key, and empty fields
- [ ] API key stored in sessionStorage, enterable via settings panel
- [ ] Design matches the dark, editorial aesthetic spec — not generic

---

*End of PRD — ready to hand to Claude Code for full implementation.*
