# Teste de skills de design para agentes de front-end

Experimento da [Agents2AI](https://agents2ai.com), por Luciano Teixeira. Execução no VS Code com o 9router. Status: **em andamento**.

## Objetivo
Descobrir se as skills de design deixam visivelmente melhor uma página feita por agente, sem aumentar muito o custo, antes de virar post ou oferta.

## Escopo (pequeno, de propósito)
- Uma única landing page fictícia: "Agents2AI — Data apps de ticket baixo" (hero, 3 benefícios, preço "sob consulta", FAQ curto, CTA).
- Stack: Next.js ou Vite + React, com Tailwind e shadcn/ui.
- Não usar dados reais de clientes, telefones nem emails.

## Passo 0: licenças antes de tudo
Antes de instalar qualquer skill, confira a licença no repositório dela e anote em `resultado.md`. Se uma skill não permitir uso comercial, ela fica fora do teste.

## Modelo fixo
Use um único modelo no 9router nas quatro rodadas, sem fallback automático para outro. Anote o nome dele no topo de `resultado.md`. Se o modelo mudar no meio do teste, refaça as rodadas que já tinham sido feitas.

## Prompt da página (idêntico em todas as rodadas, copiar e colar)
```
Crie uma landing page de uma página para "Agents2AI — Data apps de ticket baixo",
em React com Tailwind e shadcn/ui. Seções, nesta ordem:
1. Hero: título "Seu dado vira app em dias, não em meses", subtítulo de uma linha
   e botão "Quero conversar".
2. Três benefícios em cards: "Custo baixo e previsível", "Pronto em poucos dias",
   "Seu time mexe sem programar".
3. Preço: "Sob consulta", com uma frase explicando que o valor depende do escopo.
4. FAQ com 3 perguntas curtas e respostas de até 2 linhas.
5. CTA final repetindo o botão "Quero conversar".
Use fundo claro, texto escuro, alto contraste e fonte de corpo de 18 px ou mais.
A página deve ser responsiva (desktop e celular).
Não invente telefone, email nem nomes de clientes.
```

## Rodadas (mesmo prompt de página em todas)
- **A, base:** o agente gera a página sem nenhuma skill de design.
- **B, com Taste Skill:** https://github.com/Leonxlnx/taste-skill
- **C, com UI UX Pro Max:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **D, revisão com Impeccable:** https://github.com/pbakaus/impeccable aplicado sobre a melhor entre B e C.

## Regras visuais
- Fundo claro, texto escuro, alto contraste e fonte de corpo de 18 px ou mais.

## Verificação
- Usar Playwright (https://github.com/microsoft/playwright) para tirar print da página em desktop (1280 px) e em celular (390 px) em cada rodada.
- A página tem que abrir sem erro no console.

## Pastas e commits
- Uma pasta por rodada: `rodada-a/`, `rodada-b/`, `rodada-c/` e `rodada-d/`. Cada uma tem o código e uma subpasta `prints/` com `desktop.png` e `celular.png`.
- A rodada D começa como cópia da pasta vencedora entre B e C.
- Commits com o prefixo da issue, por exemplo `A2LI-13: rodada A base`.

## Entregáveis (na raiz do repositório)
1. Prints de A, B, C e D, em desktop e celular.
2. A tabela `resultado.md`, com uma linha por rodada e estas colunas:
   - tokens e custo aproximado no 9router;
   - tempo gasto;
   - erros no console;
   - nota de 1 a 5 para visual, contraste e legibilidade;
   - observações.
3. Uma recomendação em 3 linhas: qual skill adotar no kit da Agents2AI, ou nenhuma.
4. A licença de cada skill testada, conferida no passo 0, confirmando se pode ser usada comercialmente.

## Limites
- Orçamento: parar se o custo total passar de US$ 2 ou o tempo passar de 2 horas.
- Nada de dados reais, segredos ou chaves no repositório.

## Depois
Os resultados (prints, `resultado.md` e recomendação) serão publicados neste repositório, nas pastas `rodada-a/` a `rodada-d/` e na raiz.

## Referência
Este teste nasceu do post de [@double_burger_2 no X](https://x.com/double_burger_2/status/2127367679514394754) (30/11/2026), que lista 17 repositórios open source para dar a agentes de front-end um "estúdio de UI/UX" gratuito. O que medimos aqui é se essa promessa se confirma na prática, com custo e evidência visual.
