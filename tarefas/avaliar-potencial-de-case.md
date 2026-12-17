# Tarefa: avaliar potencial de um achado (Rastro)

**Entrada:** um achado da lista de `tarefas/buscar-noticias-quentes.md`.

**Saída:** nota de 0 a 22, veredito, alerta de post frio e justificativa por critério.

## 1. Responder as 8 perguntas de pesquisa antes de pontuar

As mesmas de `tarefas/buscar-noticias-quentes.md` §4. Respostas fracas = nota baixa.

## 2. Pontuar os 11 critérios (0, 1 ou 2 cada)

| Critério | 0 | 1 | 2 |
|---|---|---|---|
| Momento | sem gancho de data | em alta no nicho este mês | assunto do dia ou da semana no país (manchete nacional nas últimas 72 h, com link) |
| Porta de entrada | só entende quem é do nicho | precisa de 1 ou 2 linhas de contexto | qualquer pessoa entende em 1 linha (evento, nome ou rosto conhecido) |
| Assunto | genérico | relevante para o público | dor central do público do perfil |
| Dado | sem dado | dado conhecido | dado recente ou surpreendente |
| Contraste | inexistente | fraco | forte (dois números em tensão) |
| Identificação | fala com todo mundo | público parcialmente definido | leitor específico |
| Risco | nenhuma consequência | consequência abstrata | consequência concreta para o leitor |
| Tese | só reproduz informação | alguma interpretação | opinião própria forte |
| Visual | decorativo | relacionado | conta uma história |
| Solução | nenhuma | genérica | prática |
| CTA | inexistente | "o que acha?" | pergunta de autodiagnóstico |

Nesta fase, Visual, Solução e CTA são pontuados como **potencial**: dá para fazer isso
bem com esse achado?

## 3. Corte

| Nota | Veredito |
|---|---|
| 0 a 11 | DESCARTAR |
| 12 a 15 | ACEITÁVEL: conteúdo comum, não prioritário |
| 16 a 18 | BOM: priorizar |
| 19 a 22 | FORTE: escrever primeiro |

**Trava de alcance:** Momento 0 e Porta de entrada 0 = post FRIO. Pode sair, mas avisar
o usuário que o alcance esperado é baixo e oferecer antes um achado com gancho de momento.

**Meta:** nunca aprovar achado do Formato 1 abaixo de 16 quando houver outra opção.

## Saída

```
ACHADO: {nome curto}
Momento: {0/1/2} · {manchete + link + data}
Porta de entrada: {0/1/2} · {por quê}
Assunto: {0/1/2} · {por quê}
Dado: {0/1/2} · {por quê}
Contraste: {0/1/2} · {por quê}
Identificação: {0/1/2} · {por quê}
Risco: {0/1/2} · {por quê}
Tese: {0/1/2} · {por quê}
Visual: {0/1/2} · {por quê}
Solução: {0/1/2} · {por quê}
CTA: {0/1/2} · {por quê}
NOTA TOTAL: {soma}/22
VEREDITO: {FORTE/BOM/ACEITÁVEL/DESCARTAR}
ALERTA FRIO: {sim/não}
```
