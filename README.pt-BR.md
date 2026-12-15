# prompt-anatomy

[English](README.md) · **Português (Brasil)**

Uma skill para o Claude Code que examina o seu prompt **antes** de você rodar. Ela confere as 9 partes de um bom prompt, mostra em vermelho o que falta ou ficou vago e entrega a versão pronta.

![Um prompt vago sendo conferido: quatro partes faltando, uma fraca e o trecho reescrito](docs/demo.pt-BR.png)

*Ilustração baseada em uma execução real. No Claude Code, o resultado aparece como tabela com emojis.*

## Instalar

Pelo terminal. O comando é `/prompt`:

```bash
npx skills add mucida-claude-mods/prompt-anatomy
```

Ou como plugin, dentro de uma sessão do Claude Code no terminal. Plugins põem o próprio nome na frente do comando, então aqui ele vira `/prompt-anatomy:prompt`:

```
/plugin install prompt-anatomy --marketplace mucida-claude-mods/prompt-anatomy
```

## Usar

Digite `/prompt` e a sua ideia, do jeito que vier:

```
/prompt faz um relatório legal das vendas do mês
```

Sem nada depois, a skill confere o último prompt que você escreveu na conversa.

## Como funciona

1. **Avalia** cada uma das 9 partes, só pelo que você escreveu.
2. **Mostra o diagnóstico**: uma barra, uma tabela e os trechos fracos reescritos lado a lado.
3. **Preenche as lacunas** com a conversa e o projeto. Pergunta só o que não consegue descobrir, no máximo 3 perguntas.
4. **Entrega o prompt pronto** para copiar, com a lista do que ela supôs.
5. **Pergunta** se é para executar agora ou só copiar. Nada do rascunho é executado antes do seu sim.

### O que as cores querem dizer

| | Nota | Significado |
|---|---|---|
| 🟢 | ok | está escrito e é específico |
| 🟡 | fraco | está escrito, mas cabe mais de uma leitura |
| 🔴 | falta | não está lá, e a resposta mudaria o resultado |
| ⚪ | dispensável | não está lá, e aqui não faz diferença |

## As 9 partes

| Parte | Pergunta que responde |
|---|---|
| Papel | Quem a IA representa? |
| Objetivo | O que eu quero alcançar? |
| Contexto | O que ela precisa saber da minha situação? |
| Entradas | Que informações, arquivos e ferramentas ela usa? |
| Instruções | Como executar? |
| Restrições | O que evitar ou respeitar? |
| Exemplos | Como é um resultado bom ou ruim? |
| Formato | Como quero receber? |
| Sucesso | Como saberemos que deu certo? |

Você não precisa das 9. Uma parte só fica vermelha quando a falta dela mudaria o resultado.

## Exemplos

### Um prompt vago

**Antes**

```text
faz um relatório legal das vendas do mês
```

**Depois**

```text
Faz um relatório das vendas de novembro de 2026, por produto, comparando com outubro de 2026. O leitor sou eu, para acompanhar o mês: quero ver rapidamente o que cresceu, o que caiu e quanto cada produto pesou no total. Usa só os dados que eu colar nesta conversa; se faltar algum campo, me avisa em vez de estimar.

Formato: uma tabela com um produto por linha, colunas de vendas em outubro e em novembro, variação percentual e participação no total do mês; depois, um parágrafo com os três destaques.

Está certo quando a soma dos produtos bate com o total do mês e cada variação foi calculada sobre outubro.
```

Ela também listou o que supôs: quem lê, o mês, que os dados vêm colados na conversa e o critério de sucesso.

### Um prompt que já está bom

```
/prompt coloca esses nomes em ordem alfabética, um por linha: Marina, Caio, Beatriz, Téo, Ana
```

> ## 🟢 Já está bom
>
> 🟩🟩🟩🟩⬜⬜⬜⬜⬜

Ela avisa e não mexe no prompt.

### Um prompt para outra ferramenta

Se o rascunho é para um gerador de imagem ou outro chat, a skill escreve o prompt e diz para colar lá, em vez de oferecer executar.

## Bom saber

- Só roda quando você digita o comando. O Claude não a aciona sozinho.
- Responde no idioma do seu rascunho.
- O texto e as notas podem variar um pouco entre execuções e modelos.

## Licença

MIT
