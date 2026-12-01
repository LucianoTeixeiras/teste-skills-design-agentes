# Teste de skills de design para agentes de front-end

Experimento da [Agents2AI](https://agents2ai.com), por Luciano Teixeira. Execução no VS Code com o 9router. Status: **em andamento**.

## Objetivo
Descobrir se as skills de design deixam visivelmente melhor uma página feita por agente, sem aumentar muito o custo, antes de virar post ou oferta.

## Escopo (pequeno, de propósito)
- Uma única landing page fictícia: "Agents2AI — Data apps de ticket baixo" (hero, 3 benefícios, preço "sob consulta", FAQ curto, CTA).
- Stack: Next.js ou Vite + React, com Tailwind e shadcn/ui.
- Não usar dados reais de clientes, telefones nem emails.

## Rodadas (mesmo prompt de página em todas)
- **A, base:** o agente gera a página sem nenhuma skill de design.
- **B, com Taste Skill:** https://github.com/Leonxlnx/taste-skill
- **C, com UI UX Pro Max:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **D, revisão com Impeccable:** https://github.com/pbakaus/impeccable aplicado sobre a melhor entre B e C.

## Regras visuais (preferência do Luciano)
- Fundo claro, texto escuro, alto contraste e fonte de corpo de 18 px ou mais.

## Verificação
- Usar Playwright (https://github.com/microsoft/playwright) para tirar print da página em desktop (1280 px) e em celular (390 px) em cada rodada.
- A página tem que abrir sem erro no console.

## Entregáveis (pasta `teste-skills-design/`)
1. Prints de A, B, C e D, em desktop e celular.
2. A tabela `resultado.md`, com uma linha por rodada e estas colunas:
   - tokens e custo aproximado no 9router;
   - tempo gasto;
   - erros no console;
   - nota de 1 a 5 para visual, contraste e legibilidade;
   - observações.
3. Uma recomendação em 3 linhas: qual skill adotar no kit da Agents2AI, ou nenhuma.
4. A licença de cada skill testada, confirmando se pode ser usada comercialmente.

## Limites
- Orçamento: parar se o custo total passar de US$ 2 ou o tempo passar de 2 horas.
- Nada de dados reais, segredos ou chaves no repositório.

## Depois
Os resultados (prints, `resultado.md` e recomendação) serão publicados na pasta `teste-skills-design/` deste repositório.

## Referência
Este teste nasceu do post de [@double_burger_2 no X](https://x.com/double_burger_2/status/2127367679514394754) (30/11/2026), que lista 17 repositórios open source para dar a agentes de front-end um "estúdio de UI/UX" gratuito. O que medimos aqui é se essa promessa se confirma na prática, com custo e evidência visual.
