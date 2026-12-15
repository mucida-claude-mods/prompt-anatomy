# prompt-anatomy

**English** · [Português (Brasil)](README.pt-BR.md)

A Claude Code skill that examines your prompt **before** you run it. It checks the 9 parts of a good prompt, shows in red what is missing or vague, and hands back a finished version.

![A vague prompt being checked: four parts missing, one weak, and the rewritten line](docs/demo.png)

*Illustration based on a real run. In Claude Code the result appears as a table with emoji.*

## Install

From a shell. The command is `/prompt`:

```bash
npx skills add mucida-claude-mods/prompt-anatomy
```

Or as a plugin, at the prompt of a Claude Code terminal session. Plugins prefix their commands, so here it becomes `/prompt-anatomy:prompt`:

```
/plugin install prompt-anatomy --marketplace mucida-claude-mods/prompt-anatomy
```

## Use

Type `/prompt` followed by your idea, however rough:

```
/prompt write me a modern landing page for my bakery
```

With nothing after it, the skill checks the last prompt you wrote in the conversation.

## How it works

1. **Grades** each of the 9 parts, only by what you wrote.
2. **Shows the diagnosis**: a bar, a table, and the weak passages rewritten side by side.
3. **Fills the gaps** from the conversation and the project. It asks only what it cannot work out, 3 questions at most.
4. **Hands back the finished prompt**, ready to copy, with a list of what it assumed.
5. **Asks** whether to run it now or only copy it. Nothing in your draft is carried out before you say yes.

### What the colors mean

| | Grade | Meaning |
|---|---|---|
| 🟢 | ok | written and specific |
| 🟡 | weak | written, but can be read in more than one way |
| 🔴 | missing | absent, and the answer would change the result |
| ⚪ | not needed | absent, and it makes no difference here |

## The 9 parts

| Part | Question it answers |
|---|---|
| Role | Who does the AI act as? |
| Objective | What do I want to achieve? |
| Context | What does it need to know about my situation? |
| Inputs | Which information, files and tools does it use? |
| Instructions | How should it carry it out? |
| Constraints | What should it avoid or respect? |
| Examples | What does a good or bad result look like? |
| Format | How do I want to receive it? |
| Success | How will we know it worked? |

You do not need all 9. A part only turns red when leaving it out would change the result.

## Examples

### A vague prompt

**Before**

```text
write me a modern landing page for my bakery
```

**After** (shortened)

```text
Build a modern, one-page landing page for my bakery. The main goal is to get visitors to order by WhatsApp. Use a warm, minimal style. Sections: hero with an "Order on WhatsApp" button, featured products, about the bakery, opening hours and address, and a footer with contact links. It must look good on phones first and load fast.

I haven't supplied the real name, menu or photos, so use clearly marked placeholders. Deliver a single self-contained HTML file. It's done when the page opens without errors, the WhatsApp button is visible without scrolling on a phone, and every placeholder is listed at the end of your reply.
```

It also listed what it assumed: ordering by WhatsApp, a single HTML file, and no real content yet.

### A prompt that is already fine

```
/prompt put these names in alphabetical order, one per line: Marina, Caio, Ana
```

> ## 🟢 Already good
>
> 🟩🟩🟩🟩⬜⬜⬜⬜⬜

It says so and leaves the prompt alone.

### A prompt for another tool

If the draft is meant for an image generator or another chat, the skill writes the prompt and tells you to paste it there, instead of offering to run it.

## Good to know

- It runs only when you type the command. Claude does not trigger it by itself.
- It answers in the language of your draft. The skill file itself is written in Portuguese.
- The wording and the grades can vary a little between runs and models.

## License

MIT
