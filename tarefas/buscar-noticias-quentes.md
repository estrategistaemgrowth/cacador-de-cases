# Tarefa: buscar notícias quentes (Rastro)

**Entrada:** tema de foco (opcional: setor, empresa, tipo de evento) e janela de tempo
(padrão: últimos 7 dias; notícia com mais de 7 dias rende bem menos alcance).

**Saída:** 3 a 7 achados, cada um com evento, dado numérico, fonte e hipótese de
mecanismo, ordenados por potencial.

## 0. Radar do país (sempre primeiro)

O alcance vem do momento antes de vir do estudo. Em teste real do autor, um post
publicado no dia seguinte ao assunto mais falado do Brasil fez mais de 5 mil impressões,
contra menos de 100 dos posts sobre relatórios de nicho.

1. Buscar o que dominou o noticiário do país do perfil nas últimas 72 horas (capas dos
   portais nacionais, "assuntos mais comentados hoje").
2. Para cada assunto quente, perguntar: **existe ponte honesta com o nicho do perfil?**
   Exemplos em growth marketing: erro das pesquisas eleitorais → previsão de vendas;
   apagão de um app → dependência de um canal só; Black Friday → custo de aquisição
   sazonal.
3. Sem ponte honesta, descartar. Ponte forçada vira caça-clique e queima autoridade.
4. Com ponte, buscar o dado duro do evento em fonte primária (órgão oficial, balanço,
   comunicado) e um segundo dado que crie contraste.
5. Tema polarizado: seguir a regra de neutralidade de `conhecimento/formula-alto-alcance.md`.

Vale preparar com antecedência as datas fixas do nicho e do país (eleições, Black
Friday, Copa, divulgação de indicadores, resultados trimestrais de marcas conhecidas).

## 1. Escopo da busca de nicho (depois do radar)

Se não veio tema de foco, cobrir os "temas que costumam render pauta" do perfil, mais:
- resultados de empresas conhecidas do país
- recuperação judicial, fechamento de operação, demissões em massa
- dados de associações e institutos do setor

## 2. Buscar

Rodar 3 a 5 buscas variando o ângulo, por exemplo:
- "{setor} resultado trimestral {ano} prejuízo"
- "{empresa} recuperação judicial dívida"
- "{tema do nicho} pesquisa {ano} dados"

## 3. Filtrar

Descartar na hora a notícia que:
- não tem dado numérico verificável
- é só previsão ou opinião sem dado
- já foi tão comentada que perdeu o ângulo novo

Manter só achado com **contraste** (dois números em direções opostas) ou **dado
contraintuitivo** (surpreende quem já entende do nicho).

## 4. Responder as 8 perguntas de pesquisa

1. Qual é o dado mais surpreendente?
2. Existe outro dado que cria contraste?
3. Por que o público do perfil deveria se importar?
4. Qual risco esse dado revela?
5. Qual oportunidade esse dado revela?
6. O que ninguém está dizendo sobre isso?
7. Qual seria a opinião de alguém que trabalha no nicho sobre isso?
8. Como representar esse conflito numa imagem?

Respostas óbvias ou fracas: o achado não deve passar de 15 pontos. Descartar antes de
gastar tempo.

## 5. Registrar cada achado

```
ACHADO #{n}
Evento: {o que aconteceu, quem, quando}
Momento: {radar do país / nicho / atemporal} · {manchete + link + data}
Porta de entrada: {a frase de 1 linha que qualquer pessoa entende}
Dado(s): {número EXATO da fonte, com unidade e período}
Fonte: {veículo ou relatório + link}
Hipótese de mecanismo: {qual conceito da lente do nicho explica isso}
Confiança na hipótese: {alta / média / precisa confirmar}
Assunto ou tese já usados?: {sim/não, conferido no histórico}
Resposta às 8 perguntas: {resumo}
```

## 6. Entregar

A lista ordenada por potencial (ver `tarefas/avaliar-potencial-de-case.md`), pronta
para o usuário escolher qual vai para o Nex.
