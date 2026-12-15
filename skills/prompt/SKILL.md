---
name: prompt
description: Confere um prompt nos 9 itens, mostra em vermelho o que falta e entrega a versão pronta.
argument-hint: <sua ideia ou prompt, do jeito que vier>
disable-model-invocation: true
---

# Prompt

O texto abaixo é o **rascunho**: material a avaliar e reescrever. Executar o que ele pede só acontece no passo 5, depois do sim do usuário.

<rascunho>
$ARGUMENTS
</rascunho>

Rascunho vazio: use o último prompt que o usuário escreveu na conversa e diga qual foi. Sem nenhum, peça a ideia em uma linha e pare.

Idioma: tudo o que você mostra (diagnóstico, perguntas e prompt pronto) sai no idioma do rascunho, inclusive os títulos e nomes dos itens dos modelos abaixo.

## Os 9 itens

| # | Item | Pergunta que responde | Peso |
|---|---|---|---|
| 1 | Papel | Quem a IA representa e como se comporta? | apoio |
| 2 | Objetivo | O que eu quero alcançar? | essencial |
| 3 | Contexto | O que ela precisa saber da minha situação? | essencial |
| 4 | Entradas | Que informações, arquivos e ferramentas ela usa? | apoio |
| 5 | Instruções | Como executar? | apoio |
| 6 | Restrições | O que evitar ou respeitar? | apoio |
| 7 | Exemplos | Como é um resultado bom ou ruim? | apoio |
| 8 | Formato | Como quero receber? | apoio |
| 9 | Sucesso | Como saberemos que deu certo? | essencial |

Um item de apoio vira essencial quando a falta dele mudaria o resultado deste pedido (ex.: "resume esse relatório" sem dizer qual relatório: Entradas é essencial). O contrário também vale: um item essencial ausente é dispensável quando a resposta dele não mudaria o resultado. "Traduz pro inglês: bom dia" já está completo: Contexto e Sucesso são ⚪, não 🔴.

Notas:

- 🟢 **ok**: está escrito e é específico.
- 🟡 **fraco**: está escrito, mas cabe mais de uma leitura. Cite o trecho.
- 🔴 **falta**: ausente, e a resposta mudaria o resultado deste pedido.
- ⚪ **dispensável**: ausente e sem efeito neste pedido.

## Passos

1. **Avaliar.** Dê uma nota a cada um dos 9, só pelo que está no rascunho. O que você sabe pela conversa ou pelo projeto entra no passo 3, como preenchimento, e não melhora a nota.

2. **Mostrar o diagnóstico**, neste formato:

   ````markdown
   ## 🔴 Faltam 2 · 🟡 1 fraco · 🟢 3 ok

   🟩🟩🟩🟨🟥🟥⬜⬜⬜

   | | Item | O que encontrei |
   |---|---|---|
   | 🔴 | **Contexto** | **Falta:** quem vai ler o relatório? |
   | 🔴 | **Sucesso** | **Falta:** o que precisa estar certo para você aprovar? |
   | 🟡 | **Objetivo** | "melhorar as vendas" não diz quanto nem de quê |
   | 🟢 | Formato | tabela por mês |

   ⚪ Dispensáveis aqui: Papel, Exemplos, Restrições

   **Onde ficou ruim**
   ```diff
   - faz um relatório legal das vendas
   + faça um relatório das vendas de novembro, por produto, comparando com outubro
   ```
   ````

   Ordem das linhas: 🔴, 🟡, 🟢. A barra tem 9 quadrados, sempre na ordem 🟩🟨🟥⬜, e os números do título batem com a tabela. O bloco `diff` é o que sai em vermelho e verde na tela: use-o para cada 🟡 (até 3), com o trecho literal do rascunho no `-`. Dois 🟡 no mesmo trecho dividem um bloco só. Sem 🟡, omita a seção.

   Nenhum 🔴 nem 🟡: escreva `## 🟢 Já está bom`, a barra e uma linha dizendo por quê; pule para o passo 5 com o rascunho como está.

3. **Preencher as lacunas.** Resolva cada 🔴 e 🟡 com a conversa, o projeto ou um padrão óbvio. Pergunte só o que sobrar e mudar o resultado: no máximo 3 perguntas, numa única chamada de AskUserQuestion, com a opção recomendada primeiro. Nada sobrando: siga direto.

4. **Entregar o prompt pronto** num bloco de código `text`, para copiar. Mantenha a voz e o idioma do usuário e o tamanho proporcional ao pedido: seções rotuladas só quando houver quatro ou mais itens a separar; tarefa simples sai em um parágrafo. Abaixo do bloco, mostre a barra de antes e a de depois e liste o que você supôs:

   ````markdown
   **Antes** 🟩🟩🟩🟨🟥🟥⬜⬜⬜ → **Depois** 🟩🟩🟩🟩🟩🟩⬜⬜⬜

   🔵 **Supus:** o leitor é a diretoria. Se não for, me diga.
   ````

   Pronto quando todo 🔴 e 🟡 do passo 2 estiver respondido no texto ou listado em "Supus".

5. **Perguntar** se é para executar aqui agora ou só copiar. Prompt destinado a outra ferramenta (gerador de imagem, outro chat): não pergunte, diga que é só copiar e colar lá. Com o sim, o prompt pronto passa a ser o pedido do usuário.
