# prompt-anatomy

A Claude Code skill that checks your prompt **before** you run it. It grades the draft on 9 items, shows in red what is missing or vague, asks at most 3 questions, and hands back a finished prompt to copy or run.

The skill is written in Portuguese and answers in the language of your draft.

## Example

```
/prompt faz um relatório legal das vendas do mês
```

> ## 🔴 Faltam 3 · 🟡 2 fracos · 🟢 0 ok
>
> 🟨🟨🟥🟥🟥⬜⬜⬜⬜
>
> | | Item | O que encontrei |
> |---|---|---|
> | 🔴 | **Contexto** | **Falta:** de que negócio são as vendas e quem vai ler o relatório? |
> | 🔴 | **Entradas** | **Falta:** de onde vêm os dados das vendas e qual mês? |
> | 🔴 | **Sucesso** | **Falta:** o que precisa estar certo para você aprovar o relatório? |
> | 🟡 | **Objetivo** | "relatório legal" não diz o que você quer descobrir ou decidir com ele |
> | 🟡 | **Formato** | "relatório" pode ser texto corrido, tabela, planilha ou slides |

Then it asks what it cannot work out, writes the finished prompt, and lists what it assumed.

## Install

From a shell. The command is `/prompt`:

```bash
npx skills add mucida-claude-mods/prompt-anatomy
```

Or as a plugin, at the prompt of a Claude Code terminal session. Plugins prefix their commands, so here it becomes `/prompt-anatomy:prompt`:

```
/plugin install prompt-anatomy --marketplace mucida-claude-mods/prompt-anatomy
```

## The 9 items

| Item | Question it answers |
|---|---|
| Role | Who does the AI act as? |
| Goal | What do I want to achieve? |
| Context | What does it need to know about my situation? |
| Inputs | Which information, files and tools does it use? |
| Instructions | How should it carry it out? |
| Constraints | What should it avoid or respect? |
| Examples | What does a good or bad result look like? |
| Format | How do I want to receive it? |
| Success | How will we know it worked? |

An item only counts as missing when the answer would change the result, so a simple request does not need all 9.

## Good to know

- It runs only when you type the command. Claude does not trigger it by itself.
- It does not carry out the draft until you say yes.
- With no text, it uses your last prompt in the conversation.

## Em português

Confere seu prompt em 9 itens, mostra em vermelho o que falta ou ficou vago, faz no máximo 3 perguntas e entrega a versão pronta. Nada é executado antes do seu sim.

## License

MIT
