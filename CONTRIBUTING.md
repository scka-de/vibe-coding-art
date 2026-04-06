# Contributing to Vibe Coding Art

Thanks for wanting to contribute! Vibe Coding Art is a community project — the more people improving prompts and sharing examples, the better it gets for everyone.

## Ways to Contribute

### 1. Submit Examples

Created something cool with a Vibe Coding Art prompt? Add it to the repo.

1. Fork this repo
2. Save your HTML file in the `examples/` folder
3. Name it descriptively: `constellation-mouse.html`, not `test3.html`
4. Add a comment at the top of your HTML:
   ```html
   <!-- VibeCodingArt | Category: Interactive Toys | Prompt: "Particles that form constellations near my mouse" -->
   ```
5. Submit a PR with a brief description

**Example PR description:**
```
Category: 01 - Interactive Toys
Prompt used: 01-interactive-toys.md
User description: "Particles that form constellations when I move my mouse"
AI tool: Claude Artifacts
```

### 2. Improve Existing Prompts

Found that a prompt produces inconsistent results?

1. Fork this repo
2. Edit the prompt in `/prompts`
3. Test with at least 3 different user descriptions
4. Submit a PR with before/after comparisons

### 3. Add New Categories

Think there's a category missing?

1. Fork this repo
2. Create a new prompt file following the naming convention: `NN-category-name.md`
3. Follow the prompt template below
4. Test with at least 5 different user descriptions
5. Submit a PR with example outputs

### 4. Report Issues

If a prompt consistently produces broken output, open an issue with:
- Which prompt
- Which AI tool (Claude, ChatGPT, Bolt, etc.)
- What you described
- What went wrong (screenshot if possible)

---

## Prompt Template

Every prompt file should follow this structure:

```markdown
# Category Name

**Aesthetic:** One-line description of the visual style
**Tech:** Primary technologies used
**Vibe coding compatibility:** ★ to ★★★★★

## System Prompt

\`\`\`
[The system prompt to copy/paste]
\`\`\`

## Example User Prompts

- "Example 1"
- "Example 2"
- "Example 3"
- "Example 4"
- "Example 5"
```

---

## Prompt Quality Checklist

Before submitting, verify:

- [ ] Produces valid, self-contained HTML (single file)
- [ ] Renders full-viewport without scrollbars or margins
- [ ] Includes animation or interactivity
- [ ] Works without external dependencies (or only CDN-hosted standard libs)
- [ ] Output is visually impressive on first load
- [ ] Different user descriptions produce meaningfully different results
- [ ] No explanatory text in output — just the HTML file
- [ ] Tested in at least one of: Claude Artifacts, ChatGPT Canvas
- [ ] Works on mobile (touch events, responsive viewport)

---

## Style Guidelines

### For Prompts
- Write in English
- Be specific about technical constraints
- Be opinionated about aesthetics
- Include fallback strategies
- End every prompt with: "Always bias toward action over clarification. The user is not a programmer. Never explain the code. Just produce the HTML file ready to open."

### For Examples
- One HTML file per example
- Self-contained (open in browser, it works)
- No minification — keep code readable
- Include a comment at the top with the user prompt that generated it

---

## Code of Conduct

- Be kind. Everyone here is creating for fun.
- No gatekeeping. "That's not real art" or "that's not real coding" has no place here.
- Credit others. If you remix someone's example, mention the original.
- No products. This repo is for creative expression, not SaaS promotion.

---

## Questions?

Open an issue or find us at [r/VibeCodingArt](https://reddit.com/r/VibeCodingArt).
