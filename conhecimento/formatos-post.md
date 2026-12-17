# Formatos de Post — Índice

O squad cobre 4 famílias de estrutura, cada uma com origem e uso diferentes. **Nex
nunca aplica a estrutura errada num tipo de conteúdo errado** — Formato 1 só serve
para achado de notícia (via Rastro); Formatos 2 e 3 só servem para experiência que o
próprio usuário fornece diretamente; Formato 4 só serve para tese/framework próprio
do usuário amarrado a uma oferta.

| Formato | Nome | Origem do conteúdo | Vocabulário do nicho |
|---|---|---|---|
| **1** | Estudo de Caso Externo | Achado de notícia validado por `@rastro` | Obrigatório nomear o princípio técnico (a lente do `config/perfil.md`; em growth: CAC, LTV, unit economics) |
| **2** | Narrativa de Erro e Virada | Experiência real que o usuário conta (própria ou de cliente) | Usa o vocabulário natural da história (ex.: tráfego pago, UTM, CAC) — não força termo técnico extra |
| **3** | Diagnóstico Reflexivo | Observação/reflexão que o usuário traz (nem sempre é sobre o nicho) | Nenhum — é reflexão de trabalho/negócio em geral, não precisa de rótulo técnico |
| **4** | Provocação de Paradigma + Oferta | Tese/framework próprio do usuário, amarrado a uma oferta (webinar, evento, material) | Usa o vocabulário técnico do framework que está sendo ensinado — tom de autoridade otimista, não de alerta |

## Como decidir qual formato usar

1. **Se o conteúdo vem de uma notícia/dado externo pesquisado pelo Rastro** → Formato 1
   (`conhecimento/estrutura-post-case.md`). Sempre.

2. **Se o usuário traz uma experiência própria e ela tem arco de "erro → virada"**
   (algo que parecia estar dando certo, quebrou, foi investigado, causa raiz encontrada,
   corrigido) → Formato 2 (`conhecimento/estrutura-post-virada-pessoal.md`).

3. **Se o usuário traz uma reflexão/observação sem arco de crise** (um princípio, um
   padrão que ele nota, uma pergunta que quer levantar) → Formato 3
   (`conhecimento/estrutura-post-diagnostico.md`).

4. **Se o usuário já tem uma tese/framework formado e quer promover uma oferta**
   (webinar, evento, material) em cima dele → Formato 4
   (`conhecimento/estrutura-post-thought-leadership.md`). Tom de autoridade otimista, nunca
   de alerta — a tensão é "modelo antigo vs. modelo novo", não "erro vs. acerto".

5. **Se não estiver claro qual dos 2 e 3**, Nex pergunta ao usuário em vez de assumir —
   nunca forçar uma experiência sem crise dentro do arco do Formato 2, nem forçar uma
   crise real dentro do tom mais frio do Formato 3.

## Regra que evita o erro já cometido uma vez

Formatos 2 e 3 NÃO precisam de uma frase do tipo "isso tem nome técnico: X" nem de
citar termos técnicos do nicho que não estavam na história original do usuário.
Essa exigência é exclusiva do Formato 1. Forçar jargão do nicho em uma história que
não tinha esse vocabulário foi o erro identificado pelo usuário — não repetir.
