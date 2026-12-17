# Caçador de Cases

Dois agentes para o Claude Code que transformam notícia do dia ou experiência sua em
post de LinkedIn e carrossel de Instagram, para **qualquer nicho**. Você configura o
assunto num arquivo só, pede "acha uma notícia quente pra virar post" e recebe uma
página HTML com o post, os slides, as legendas, as hashtags, o checklist do algoritmo
e o prompt da imagem, tudo com botão de copiar.

![Preview gerado pelo squad](docs/preview.png)

**Exemplo real:** [abrir a demonstração](https://estrategistaemgrowth-hub.github.io/cacador-de-cases/).
É o post "A BYD deveria mandar flores pra Ford", que fez 99.209 impressões e 56
comentários no LinkedIn do autor.

## O que ele faz

| Agente | Papel |
|---|---|
| **Rastro** | Varre o noticiário do país e do seu nicho, acha o dado com contraste e dá nota de 0 a 22 para o potencial de alcance de cada achado |
| **Nex** | Escreve o post, o carrossel e as legendas, revisa em 3 portões (repetição, cara de IA, fidelidade ao dado) e monta o preview HTML |

Quatro formatos de post, cada um com a sua estrutura:

1. **Estudo de caso externo:** notícia do dia lida pela lente do seu nicho
2. **Erro e virada:** uma experiência sua que deu errado e foi corrigida
3. **Diagnóstico reflexivo:** uma observação sua, sem arco de crise
4. **Provocação + oferta:** uma tese sua amarrada a evento, material ou serviço

O método veio de posts publicados de verdade e medidos: o que dá alcance, o que só
dá curtida e o que morre com menos de 100 impressões. Está tudo em `conhecimento/`.

## Como usar

**Pré-requisito:** [Claude Code](https://claude.com/claude-code) (terminal, VS Code ou
desktop). Também funciona com outros agentes que leem `AGENTS.md`.

1. Clone o repositório:
   ```bash
   git clone https://github.com/estrategistaemgrowth-hub/cacador-de-cases.git
   cd cacador-de-cases
   ```
2. Abra `config/perfil.md` e troque o exemplo pelo seu assunto: nicho, conceitos do
   nicho, seu nome, público, tom e estilo de imagem. Tem exemplos prontos para
   advocacia tributária, nutrição esportiva e finanças pessoais. Se você pular esse
   passo, o agente pergunta os campos principais na primeira conversa.
3. Abra o Claude Code na pasta e peça:
   - "Busca notícia quente pra virar post"
   - "Quero contar uma experiência: {sua história}"
   - "Tenho uma tese e um webinar dia 20, escreve o post"

O resultado sai em `saida/AAAA-MM-DD-{assunto}.html`. Abra no navegador, copie o que
precisar e publique você mesmo. O squad não posta nada sozinho.

## Estrutura

```
config/perfil.md      ← o único arquivo que você edita
CLAUDE.md             orquestração (o Claude Code lê sozinho)
agentes/              Rastro e Nex
tarefas/              o passo a passo de cada etapa
checklists/           algoritmo do LinkedIn, do Instagram e anti-IA
conhecimento/         fórmula de alcance, hooks, estruturas, parâmetros dos algoritmos
fluxos/pipeline.md    os 3 caminhos de entrada
templates/            o preview HTML
saida/                onde os posts gerados ficam
```

Para calibrar a voz, cole posts que funcionaram no seu nicho em
`conhecimento/referencias/`. Depois de publicar, registre o post em
`conhecimento/historico-posts-publicados.md` para o squad não repetir assunto.

## Autor

Feito por **Robson Fernandes**, estrategista em growth marketing e agentes de IA. Eu
uso este squad toda semana no meu próprio LinkedIn.

Se você quer estruturar o comercial da sua empresa ou colocar agentes de IA para
trabalhar no seu time, é isso que eu faço:
**[estrategistaemgrowth.com](https://estrategistaemgrowth.com/)**

- LinkedIn: [linkedin.com/in/estrategistaemgrowth](https://www.linkedin.com/in/estrategistaemgrowth)
- Instagram: [@estrategistaemgrowth](https://www.instagram.com/estrategistaemgrowth/)

Se o squad te ajudou, deixe uma estrela no repositório e me marque no post que ele
gerou.

## Licença

[MIT](LICENSE). Use, adapte e distribua à vontade, mantendo o aviso de copyright.
