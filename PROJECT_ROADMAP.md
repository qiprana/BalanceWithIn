# BalanceWithIn — Project Roadmap

**Identity:** BalanceWithIn  
**Tagline:** Establishing Deeper Connection  
**Parent:** An AatmikJoy exploration  
**Working alternative name:** InnerBalance (can rename later).

## Purpose

Create a welcoming daily space where a teenager (around age 13) or adult can learn what connecting with oneself actually means. Begin with awareness and expression rather than assuming the visitor already feels gratitude, calm, or positivity.

A person can arrive feeling happy, worried, angry, sad, numb, uncertain, or many things at once. There is no right feeling, required gratitude, or expectation to become positive by the end.

Core invitation: **Come as you are. Notice. Name. Express. Reflect. Nourish.**

## Foundation — completed December 3, 2026

- [x] Create a separate `qiprana/BalanceWithIn` GitHub repository.
- [x] Copy the working DailyAffirmations site, including original player, audio, and video without modifying its behavior.
- [x] Change the visible site brand and homepage header to BalanceWithIn / Establishing Deeper Connection.
- [x] Keep `qiprana/DailyAffirmations` unchanged.
- [ ] Enable GitHub Pages publishing for this new repository and verify live links on desktop and mobile.

## Phase 1 — A guided Today flow

Adapt the useful tools from AatmikJoy Today (`qiprana/AatmikJoy`, `assets/today.js` and `index.html#/today`) into the new site's easy-to-follow, one-step-at-a-time layout.

1. **Arrive:** “What's going on with me right now?” Include “I don't know,” “many things,” and “not much.”
2. **Notice:** Offer events, body sensations, and a short emotion vocabulary, so people do not need to identify an emotion upfront.
3. **Name:** Offer a broader spectrum of emotions and simple examples of similar feelings (hurt vs frustrated, worried vs overwhelmed). Let people choose multiple feelings.
4. **Express:** Keep **Flush Out** as temporary expressive writing that is cleared on request and is not saved as a journal entry.
5. **Reflect:** One helpful daily prompt, optional brief answer, and the choice to save it.
6. **Nourish:** A tiny, optional action: mindful breathing, rest, stretch, kind boundary, reflection, or affirmation.
7. **Close:** Ask “What did I notice or need?” without requiring a mood improvement.

Use the familiar InnerDivine journey layout: simple choices, large readable text, clear progress, sensible mobile layout, and controls that are never overwhelming.

## Phase 2 — Emotional spectrum

- [ ] Build original interactive emotional-vocabulary groups; do not copy a third-party wheel design.
- [ ] Let visitors explore emotions using an event, bodily cues, or feeling words.
- [ ] Teach age-accessible distinctions, examples, and needs beneath emotions.
- [ ] Allow mixed and neutral experiences; avoid labeling feelings as good/bad or high/low worth.
- [ ] Add a light “before / after” check-in without pressuring positive change.

## Phase 3 — Reflection and expression

- [ ] Add short optional journal prompts that rotate daily for diverse emotional states.
- [ ] Separate **Flush Out (discard)** from **My Reflections (save)** visibly.
- [ ] Make privacy explicit: journal entries saved only in this browser are visible to other users of the same device.
- [ ] Add backup/export and restore for saved reflections before encouraging prolonged use.
- [ ] Allow skipping writing or using brief multiple-choice entries.

## Phase 4 — Micro-habits and 30–60-day journey

- [ ] Make a 30-day beginner journey, with an optional 60-day expansion.
- [ ] Organize stages: Notice, Name, Express, Understand, and Nourish.
- [ ] Offer 30-second, 1-minute, 2-minute, and longer options.
- [ ] Track streak, total completed days, and milestones without penalizing missed days.
- [ ] Add repeatable practices and optional nonintrusive prompts.
- [ ] Keep affirmations optional; gratitude may arise naturally rather than being required.

## Phase 5 — Quality and accessibility

- [ ] Test Safari and Chrome on Mac, plus mobile screens.
- [ ] Ensure all audio/video controls and original player work after the new pages are integrated.
- [ ] Test local saving, delete/discard behavior, export/import, browser privacy caveats, and progress reset.
- [ ] Provide gentle human-support guidance when an emotion is overwhelming. This is an exploratory wellness tool, not diagnosis or therapy.

## Boundaries

- The original DailyAffirmations project is a **separate, untouched repository**.
- Keep the existing embedded player exactly as it is until the user explicitly requests player changes.
- Avoid adding accounts, servers, or databases without a clear need and permission.
- Keep content suitable for teenagers as well as adults.
- Build in small verifiable steps, preserving working features as we go.

## Next implementation target

**Phase 1: Guided Today flow** with accessible check-in and the existing AatmikJoy **Flush Out** pattern. This has not yet been implemented in BalanceWithIn.
