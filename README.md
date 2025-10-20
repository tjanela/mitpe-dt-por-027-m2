# Initial Prompt Development

The project objective is to create a simple landing page for a product that automates digital marketing processes for micro and small companies of the tourism sector in Portugal.

## Claude Sonnet 4.5 Desktop Prompt:

<pre>
Help me craft a prompt for claude code. The prompt should instruct claude to build a static HTML with no dependencies. The HTML should depict a landing page for a digital marketing automation platform that targets micro and small companies of the tourism industry. For a small monthly fee several things are included:
* Domain
* Website
* Email Accounts
* Productivity Suite
* Social Media Management
</pre>
Result:

<pre>
Create a static HTML landing page for a digital marketing automation platform called "TourismGrow" that targets micro and small tourism businesses. 

TECHNICAL REQUIREMENTS:
- Single HTML file with inline CSS and JavaScript
- No external dependencies, libraries, or frameworks
- Fully responsive design that works on mobile, tablet, and desktop
- Modern, professional appearance with smooth animations

CONTENT TO INCLUDE:
- Hero section with compelling headline emphasizing affordability and ease for small tourism businesses
- Clear value proposition: "Everything you need to grow your tourism business in one simple package"
- Pricing: Emphasize the "small monthly fee" (use "$49/month" as placeholder)
- Feature highlights with icons (use HTML entities or CSS for simple icons):
  * Custom Domain
  * Professional Website
  * Business Email Accounts
  * Productivity Suite (calendar, tasks, file storage)
  * Social Media Management Tools
- Benefits section explaining how this helps tourism businesses specifically
- Social proof section (placeholder testimonials from fictional tourism businesses)
- Clear call-to-action buttons throughout ("Start Free Trial" or "Get Started")
- Footer with simple navigation

DESIGN DIRECTION:
- Use a tourism-friendly color palette (think travel, adventure, trust)
- Clean, modern design that doesn't feel overwhelming
- Emphasize simplicity and "all-in-one" convenience
- Include subtle animations on scroll or hover
- Make CTAs prominent and action-oriented

Create a landing page that would convince a busy bed & breakfast owner or tour operator that this platform will save them time and help them grow their business without technical complexity.

</pre>

I fed this to claude code.

The result is in tourismgrow-landing-v1.html

---

Technically speaking it's a good starting point. Self contained, no external deps, and responsive without breaking out of the box. 
The emojis are a bit off (using the Hospital emoji for the website card, or the calendar for the productivity suite, which means different things in the tourism sector, such as travel dates). I'll now ask specifically for adjustments to these two components.

---

Went to ChatGPT 5 for a design improvement that caters to these SMEs.

Here is the output for Claude Code:

<pre>
=====================================
BRAND SYSTEM (Portugal-authentic)
=====================================
Tokens (define in :root):
  --ink: #2B2F33;            /* neutral text */
  --white: #FFFFFF;
  --off-white: #F9F7F3;      /* canvas */
  --blue-pt: #004C8C;        /* primary */
  --terracotta: #B5522F;     /* secondary */
  --sand: #F3D9A3;           /* light base */
  --olive: #8C9E6D;          /* supportive */
  --sky: #4FA3D1;            /* focus + info */
  --coral: #F26C63;          /* sparing alerts */

Semantic aliases:
  --color-bg: var(--off-white);
  --color-text: var(--ink);
  --brand-primary: var(--blue-pt);
  --brand-secondary: var(--terracotta);
  --brand-accent-1: var(--sky);
  --brand-accent-2: var(--coral);
  --surface: var(--white);
  --border: color-mix(in srgb, var(--blue-pt) 12%, transparent);
  --muted: color-mix(in srgb, var(--ink) 12%, transparent);

=====================================
FILES & TASKS
=====================================
1) Create/replace a single stylesheet at: `public/css/brand.css` (or equivalent) with the CSS below.
2) Remove any library CSS imports. Do NOT add new dependencies.
3) Replace old hex values across the project with the variables. Prefer semantic tokens (e.g., --brand-primary) over raw brand hues.
4) Ensure all interactive elements have :hover, :focus-visible, and disabled styles.
=====================================
ACCCESSIBILITY
=====================================
- Ensure body text contrast meets WCAG AA (>= 4.5:1). Use our palette; adjust only if specific spots fail.
- Hover must not be color-only; buttons already change brightness and links underline on hover.
- All focusable elements must have :focus-visible outlines (already defined).

=====================================
CLEANUP & DIFF
=====================================
- Replace all hardcoded color values with variables (grep for #[0-9a-fA-F]{3,6}).
</pre>

I fed this to claude code.

The result is in tourismgrow-landing-v2.html

# Results Critique and How are we using vibe coding at Bliss

The execution speed of coding assistants such as claude code/cursor/gh copilot is astonishing. The output still needs human critique and judgement. We often use a healthy mix of vibe coding and traditional coding approaches. Human judgement and past experience inform when should we hand over the steering wheel.
Common use cases of "vibe coding" at Bliss:

- generate project initialization with a common prompt (it's easier to update a prompt than a repository with all the project initialization)
- generate boilerplate/scaffolding code
- generate first versions of solutions to problems that have been solved and are of public domain
- generate api client code based on specs
- generate MCP descriptions based on OpenAPI descriptions
- generate documentation for new/existing code bases
- generate test cases
- generate alpha stage PoCs quickly

Screenshot of v2

![](tourismgrow-landing-v2.jpg)