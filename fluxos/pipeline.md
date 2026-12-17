# Fluxos: 3 caminhos de entrada, a mesma saída (LinkedIn + Instagram em HTML)

Detalhes de cada formato em `conhecimento/formatos-post.md`.

## Caminho A: notícia externa (Formato 1)

```
Rastro  tarefas/buscar-noticias-quentes.md      → lista de achados
Rastro  tarefas/avaliar-potencial-de-case.md    → nota 0-22 + veredito (por achado)
[você escolhe o achado]
Nex     tarefas/escrever-post-case.md           → post (17 batidas) + hashtags
Nex     tarefas/escrever-carrossel-case.md      → 7-10 slides + legendas + hashtags
Nex     tarefas/verificar-post-antes-de-entregar.md → 3 portões, no máximo 3 ciclos
Nex     tarefas/gerar-preview-html.md           → saida/{data}-{slug}.html
```

Quando usar: "busca notícia quente pra virar post", "acha um case novo".

## Caminho B: experiência sua (Formato 2 ou 3)

```
[você conta a experiência ou reflexão; não passa pelo Rastro]
Nex     tarefas/escrever-post-experiencia.md    → identifica Formato 2 ou 3
                                                  (se ambíguo, pergunta antes)
Nex     tarefas/escrever-carrossel-case.md
Nex     tarefas/verificar-post-antes-de-entregar.md
Nex     tarefas/gerar-preview-html.md
```

Quando usar: você cola um caso próprio, um erro que cometeu, uma observação.

## Caminho C: tese + oferta (Formato 4)

Igual ao B, com a oferta do `config/perfil.md` §7 (evento, material, serviço) e a data
concreta. Link sempre nos comentários, nunca no corpo do post.

## Regras que valem para os três

- **Mesma tese nas duas redes:** o carrossel nunca contradiz o post de LinkedIn.
- **Sem repetição:** antes de aprovar um achado, conferir
  `conhecimento/historico-posts-publicados.md`.
- **Fidelidade de vocabulário:** Formatos 2 e 3 não recebem jargão do nicho que não
  estava na sua história; só o Formato 1 exige nomear o conceito técnico.
