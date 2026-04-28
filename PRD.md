# PRD: Personalized Cold Email Generator
**Version:** 1.1  
**Author:** MBA Coding Assignment  
**Status:** Implemented  
**Last updated:** April 2026

> v1.1 changes from v1.0: light mode color scheme, per-card regenerate with custom instructions, sender profile saved to localStorage.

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
| Sender's Context & Ask | Textarea | Yes | Who the sender is, what they're asking for. Auto-fills from saved profile if present. |
| Goal / Occasion | Select dropdown | No | e.g., Job referral, Intro call, Partnership, Investor meeting, Mentorship, Other |
| Additional Context | Textarea | No | Shared alma mater, mutual connection, recent news hook, etc. |

- "Generate" CTA button — primary action, full-width or prominent
- Light inline validation: both required fields must be non-empty before generation
- Character count hint on the background textarea (ideal: 100–500 chars)

### 3.2 Sender Profile (localStorage)
- Below the Sender's Context field, show an inline text link: **"Save as my profile"**
- On click: saves the field value to `localStorage`. Link changes to **"Profile loaded · Clear"**
- On page load: if a saved profile exists, auto-fill the Sender's Context field and show "Profile loaded · Clear"
- **Clear**: removes from `localStorage`, updates link to "Save as my profile" (field content preserved)
- Saved profile is per-browser, per-device — no backend or sync

### 3.3 Generation
- On "Generate" click: call Claude API with a structured prompt (see Section 5)
- Show a loading state with skeleton cards or animated placeholder while awaiting response
- Target response time: under 8 seconds
- Model: `claude-sonnet-4-20250514`

### 3.4 Output: Three Email Variant Cards
Each card contains:
- **Tone badge** (color-coded label): e.g., "Direct & Confident", "Warm & Curious", "Mutual Value"
- **Strategy label** (1 sentence, italicized): explains the angle
- **Subject line** (bold, clearly labeled)
- **Email body** (full text, readable line length ~65 chars)
- **"What to change?" input**: optional free-text field above the card action buttons
- **Copy Email button**: copies subject + body to clipboard with a brief "Copied!" confirmation state
- **Regenerate button** (per card): re-calls the API for that specific variant's tone only, replacing just that card's content

### 3.5 Per-Card Regenerate with Custom Instructions
- Each card has a text input above the action buttons: placeholder "What to change? (optional) — press Enter to regenerate"
- If left empty: regenerates the same tone with no additional instruction (existing behavior)
- If filled: appends the instruction to the regenerate prompt so the LLM incorporates the change (e.g. "make it shorter", "add a specific ask for a 20-min call", "more casual tone")
- Pressing **Enter** in the field triggers regenerate (no need to click the button)
- Clicking the card enters loading state (spinner overlay on that card only); other cards remain unchanged
- All regenerate buttons disabled during any active regeneration

### 3.6 Visual Differentiation Between Cards
Each card must be visually distinct, not just labeled differently:
- **Card 1 – Direct & Confident**: Accent color: navy blue. Badge style: solid fill.
- **Card 2 – Warm & Curious**: Accent color: amber. Badge style: soft/muted.
- **Card 3 – Mutual Value**: Accent color: emerald green. Badge style: outlined/subtle.
- Each card uses its accent color on the left border, badge, and copy/regenerate button hover state.

### 3.7 No Backend Required
- All logic runs in the browser
- API key entered by user in a small settings panel
- No server, no database, no auth

---

## 4. UI/UX Description

### 4.1 Overall Aesthetic Direction
**"Editorial Utility"** — the app looks like a premium SaaS tool, not a hackathon demo. Clean typographic hierarchy, generous whitespace, subtle depth through shadow and layering. Light mode: warm off-white background, white cards, dark text.

**Typography:** `DM Serif Display` for the headline and app name. `Sora` for all body/UI text. Avoid Inter, Roboto, Arial.

**Color palette:**
- Background: `#f2f0eb` (warm off-white)
- Surface/card: `#ffffff`
- Border: `#e0dcd6`
- Text primary: `#1c1b1f`
- Text secondary: `#706e78`
- Card 1 accent: `#3b6fd4` (navy blue)
- Card 2 accent: `#c96b28` (amber)
- Card 3 accent: `#2e9467` (emerald)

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
│   └──────────────────────────────────────────────────────┘     │
│                                                                 │
│   ┌──────────────────────────────────────────────────────┐     │
│   │ Your context & what you're asking for *              │     │
│   │ (Who you are, what you want from this email)         │     │
│   └──────────────────────────────────────────────────────┘     │
│   Save as my profile                                            │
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

---

### 4.3 Screen: Loading State

- The 3-card grid area appears immediately with skeleton/shimmer cards in each position
- Each skeleton card shows animated shimmer bars for badge, subject, and body areas
- Rotating progress message: "Reading the room…" → "Crafting your angles…" → "Almost ready…"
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
│ [email body...]  │  │ [email body...]  │  │ [email body...]  │
│                  │  │                  │  │                  │
│ [What to change?]│  │ [What to change?]│  │ [What to change?]│
│ [Copy] [↺ Regen] │  │ [Copy] [↺ Regen] │  │ [Copy] [↺ Regen] │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

- Each card has a 3px left border in its accent color
- Tone badge uses a colored pill/chip
- Strategy label in secondary text color, italic, below the badge
- Divider between strategy and email content
- "What to change?" input above card action buttons — optional, press Enter to regenerate
- Two buttons at the bottom: "Copy Email" and "↺ Regenerate"
- On Copy click: button flashes "Copied ✓" for 1.5 seconds then reverts
- On Regenerate click: spinner overlay appears on that card only; others remain unchanged

---

### 4.5 API Key Settings Panel
- Small gear icon in top-right corner
- Clicking opens an inline dropdown with a single input: "Anthropic API Key"
- Key is stored in `sessionStorage` (not localStorage, for security)
- If no key present and user clicks Generate: inline error "Add your API key in settings (⚙)"

---

## 5. API Prompt Design

### 5.1 System Prompt

```
You are an expert cold email copywriter who has helped founders, executives, and job seekers get responses from people they deeply admire. You understand what makes cold emails actually work: specificity, a clear ask, brevity, and genuine human voice.

Your job is to write 3 cold email variants for the user. Each variant must take a fundamentally different strategic angle — not just a tonal tweak of the same structure.

**The 3 variants you must write:**

1. **Direct & Confident** — Gets to the point within the first sentence. Respects the recipient's time. No flattery, no hedging. Concise and assured.

2. **Warm & Curious** — Opens with genuine curiosity about the recipient's work or a real observation. Builds a human moment before making the ask. Never sycophantic.

3. **Mutual Value** — Frames the ask as a two-way exchange. What does the sender bring to the table? What's in it for the recipient?

**Hard rules:**
- Each email must be 100–180 words max (body only, not subject)
- Subject lines must be under 10 words — no clickbait, no all-caps
- No generic openers
- Each email must reference something specific from the target's background
- First person, active voice, natural sentence rhythm
- No bullet points inside the email body

**Output format (strict JSON):**
Return a JSON array with exactly 3 objects. No markdown fences, no preamble.
```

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

### 5.3 Per-Card Regenerate Prompt

When regenerating a single card, the user may optionally provide a change instruction. If provided, it is appended to the prompt:

```javascript
const noteClause = note
  ? `\n\n**Specific change requested by the user:** ${note}\nIncorporate this instruction while maintaining the tone, strategic angle, and output schema.`
  : '';

const regeneratePrompt = `
Here is the context for the cold email:

**Target person's background:**
${targetBackground}

**Sender's context and ask:**
${senderContext}

**Goal / occasion:** ${goal || "Not specified"}

**Additional context:** ${additionalContext || "None provided"}${noteClause}

Write ONLY the "${toneLabel}" variant. Return a JSON array with exactly 1 object using the same schema as before.
`.trim();
```

### 5.4 API Call Implementation

```javascript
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
    messages: [{ role: "user", content: userPrompt }]
  })
});
```

**Required header:** `"anthropic-dangerous-direct-browser-access": "true"` for browser-based API calls.

---

## 6. Edge Cases & Error Handling

| Scenario | Behavior |
|---|---|
| Missing API key | Inline error below Generate button: "Add your API key in settings (⚙)" |
| Required fields empty | Inline field-level error below each empty field |
| API returns malformed JSON | Error state in card grid with retry button |
| API rate limit / 429 | Toast: "Rate limit hit — wait a moment and try again" |
| Network error | Toast: "Connection error — check your internet and API key" |
| API key invalid / 401 | Toast: "Invalid API key — check your settings" |
| User clicks Generate mid-generation | Button disabled during active generation |
| Regenerate while another regeneration in progress | All regenerate buttons disabled during any active call |
| Regenerate note field empty | Regenerates with no additional instruction (default behavior) |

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
- Dark/light mode toggle
- Internationalization / non-English emails
- Integration with LinkedIn API to auto-pull bios
- Backend server or database
- Cross-device profile sync (profile is localStorage only)

---

## 8. Implementation Notes

### File Structure
Single `index.html` file with embedded CSS and JavaScript. No build step, no Node.js server. Hosted via GitHub Pages.

### Fonts (Google Fonts)
```html
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Sora:wght@300;400;500;600&display=swap" rel="stylesheet">
```

### CSS Variables
```css
:root {
  --bg: #f2f0eb;
  --surface: #ffffff;
  --border: #e0dcd6;
  --text: #1c1b1f;
  --text-secondary: #706e78;
  --accent-blue: #3b6fd4;
  --accent-amber: #c96b28;
  --accent-green: #2e9467;
  --radius: 12px;
  --shadow: 0 4px 24px rgba(0,0,0,0.08);
}
```

### State
- `emails`: array of 3 email objects (or null)
- `loading`: boolean for full generation
- `cardLoading`: array of 3 booleans for per-card regenerate
- `lastInputs`: stored on generate, reused for regenerate calls
- API key: `sessionStorage`
- Sender profile: `localStorage`

---

## 9. Success Criteria

- [x] Form accepts all 4 inputs and validates required fields
- [x] Generate button calls the Claude API and returns 3 parsed email objects
- [x] 3 cards render with correct content, visually distinct accent colors
- [x] Each card shows: tone badge, strategy label, subject line, body
- [x] Copy button works and shows confirmation state
- [x] Per-card Regenerate works independently without affecting other cards
- [x] Per-card Regenerate accepts optional custom instructions and passes them to the LLM
- [x] Loading states (skeleton + spinner) show during all async operations
- [x] Error states display for API failures, invalid key, and empty fields
- [x] API key stored in sessionStorage, enterable via settings panel
- [x] Sender context auto-saves to localStorage; auto-fills on return visit
- [x] Design matches light editorial aesthetic — warm off-white, clean typography
- [x] Hosted on GitHub Pages, accessible via public URL

---

*End of PRD v1.1*
