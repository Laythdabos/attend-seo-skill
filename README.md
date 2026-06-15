# attend-seo-rewriter

A Claude Skill that rewrites marketing and web copy for **Attend** (Attend Health / Attend Wealth Management) — the physician-focused financial independence platform — to be more SEO-optimized while preserving Attend's brand voice.

---

## What it does

Paste in any chunk of Attend copy and the skill returns:

1. **Rewritten copy** with better keyword coverage, natural keyword placement, and scannable structure — no meaning lost, no keyword stuffing.
2. **Bolded SEO keywords** using markdown (`**like this**`) directly in the rewritten text, so it's immediately obvious which terms are doing the SEO work.
3. **Target keyword list** — the 3–7 keywords it optimized for.
4. **Suggested meta tags** — a meta title (<60 chars) and meta description (<155 chars) when the copy is for a webpage.

---

## Who it's for

The **Attend content and marketing team**. Use it whenever you're writing or refreshing:

- Homepage sections
- Service page copy (financial planning, investment management, insurance, etc.)
- Blog post intros and body text
- About / team page content
- Calculator landing pages
- Ad copy or social captions that need keyword grounding

---

## Installation

1. Copy the `attend-seo-rewriter/` folder into your Claude Code skills directory:
   - **Mac/Linux:** `~/.claude/skills/`
   - **Windows:** `%USERPROFILE%\.claude\skills\`

2. Restart Claude Code (or reload skills if the option is available).

The skill is now active. Trigger it by asking Claude things like:

- *"Optimize this for SEO"* — then paste your copy
- *"Rewrite this copy for search"*
- *"Make this rank better"*
- *"Add keywords to this page section"*
- *"SEO this text"*
- *"Help this content rank on Google"*

---

## Example

**You type:**
```
Optimize this for SEO:

We help doctors manage their money and plan for the future. Our team of advisors works with physicians to make sure they're on track financially.
```

**Claude returns:**

---
### Rewritten Copy

**Physician financial planning** looks different when your advisors actually understand a doctor's life. At Attend, we work exclusively with **physicians** to build strategies that tackle **medical school debt**, accelerate your path to **financial independence for doctors**, and keep your wealth growing — at every stage of your career.

---
### Target Keywords

- physician financial planning
- physicians
- medical school debt
- financial independence for doctors

---
### Meta Tags

**Meta Title:** Physician Financial Planning | Attend Wealth
**Meta Description:** Attend helps physicians manage wealth, tackle medical school debt, and reach financial independence — advice built for doctors, by doctors.

---

---

## Brand context

Built for **Attend** — *"Take care of you."*

A modern financial independence platform created for physicians, by physicians. Voice pillars: **Inspiring · Authentic · Trusted.**

Keyword themes the skill prioritizes:
- Physician financial planning
- Financial independence for doctors
- Medical school debt / student loan repayment strategy
- Wealth management for physicians
- Doctor financial advisor / doctor finances
- Financial wellness for physicians

---

## File structure

```
attend-seo-rewriter/
├── SKILL.md      # The skill definition (YAML frontmatter + instructions + examples)
└── README.md     # This file
```
