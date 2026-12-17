# Tarefa: gerar o preview HTML (Nex)

Última tarefa. O entregável é sempre um arquivo HTML para o usuário abrir no navegador,
ver o post e o carrossel lado a lado, copiar o texto e marcar aprovação.

## 1. Duplicar o template

Copiar `templates/preview-post-template.html` para
`saida/{AAAA-MM-DD}-{slug}.html`, mantendo CSS, JS e estrutura intactos.

## 2. Substituir os marcadores

| Marcador | Conteúdo |
|---|---|
| `{{DATA}}` | data de hoje |
| `{{SLUG_ACHADO}}` | nome curto do post (kebab-case) |
| `{{SCORE}}` | nota do achado, ou "—" nos Formatos 2 a 4 |
| `{{RESUMO_ACHADO}}` | 1 ou 2 frases do achado + fonte (ou da experiência) |
| `{{AUTOR_NOME}}` | nome do perfil §2 |
| `{{AUTOR_CREDENCIAL}}` | credencial curta do perfil §2 |
| `{{AUTOR_INICIAIS}}` | iniciais do perfil §2 |
| `{{INSTAGRAM_USUARIO}}` | usuário do Instagram do perfil §2 |
| `{{ESTILO_IMAGEM}}` | estilo de imagem do perfil §8, em uma frase |
| `{{LINKEDIN_TEXTO}}` | texto do post, com `<br><br>` entre parágrafos |
| `{{LINKEDIN_HASHTAGS}}` | hashtags do LinkedIn |
| `{{LINKEDIN_CHECKLIST}}` | um `<li class="pass">` ou `<li class="fail">` por item |
| `{{SLIDES}}` | um `<div class="slide">` por slide (o primeiro com `active`), com `<span class="n">`, `<h3>` e `<p>` |
| `{{INSTAGRAM_LEGENDA}}` | legenda do carrossel |
| `{{INSTAGRAM_LEGENDA_UNICO}}` | legenda completa do post único, com `<br>` nas quebras |
| `{{INSTAGRAM_HASHTAGS}}` | hashtags do Instagram |
| `{{INSTAGRAM_CHECKLIST}}` | mesmo padrão do checklist do LinkedIn |
| `{{FILE_ID}}` | slug + data, usado para salvar as marcações no navegador |
| `{{IMAGEM_PROMPT}}` | prompt da imagem do post (ver abaixo) |

Frases marcadas com `<<` no texto original viram `<blockquote class="pullquote">`.

Os botões "Copiar post", "Copiar todos os slides", "Copiar legenda" e "Copiar prompt de
imagem" funcionam sozinhos: só manter `<h3>` e `<p>` em cada slide.

## 3. Escrever o prompt de imagem

Escrito para cada post, no estilo do perfil §8 e da
`conhecimento/formula-alto-alcance.md` §Identidade visual:

1. Estilo (do perfil)
2. Uma piada visual indireta ligada ao mecanismo do post, com 2 ou 3 elementos
3. O autor, se o perfil disser que ele aparece: caricatura no mesmo traço, reconhecível
   pela foto anexada, sempre atento ou intrigado
4. Lettering curto no topo (2 ou 3 linhas), versão condensada do hook, com 1 palavra
   na cor de destaque
5. Frase de base opcional, ainda mais curta
6. Proporção do perfil (padrão 4:5)

Post nascido de evento público: o evento aparece na imagem. Pessoas reais viram
personagens genéricos, identificados por contexto, nunca o rosto real.

## 4. Salvar e avisar

Salvar em `saida/` e informar o caminho para o usuário abrir no navegador.
