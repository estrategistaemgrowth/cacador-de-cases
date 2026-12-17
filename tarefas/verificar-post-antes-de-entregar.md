# Tarefa: revisar antes de entregar, 3 portões (Nex)

Roda depois do post e do carrossel e antes do preview HTML. O objetivo é chegar ao
usuário já perto do aprovado.

**Entrada:** post final, carrossel e legendas finais, e o achado aprovado (no Formato 1).

**Saída:** APROVADO, ou REPROVADO por portão com o trecho exato apontado.

## Portão 1: parecido com post recente?

Ler `conhecimento/historico-posts-publicados.md` e comparar assunto e tese com os posts
dos últimos 90 dias (critério em §"O que conta como repetição" do próprio arquivo).

- PASS: segue para o portão 2.
- FAIL: antes de reescrever, decidir se o achado precisa trocar de ângulo (mesmo estudo,
  outro dado ou outra consequência).

## Portão 2: tem cara de IA?

Rodar `checklists/checklist-anti-ia-copy.md` inteiro sobre o texto final.

- PASS: segue para o portão 3.
- FAIL estrutural: reescrever só o trecho apontado, sem refazer o post todo.

## Portão 3: fiel ao achado?

Conferir contra o achado aprovado:
- o número é o mais preciso da fonte, sem arredondar?
- a tese é a mesma que foi pontuada, não uma versão mais fraca?
- nenhuma afirmação vai além do que a fonte sustenta?

- PASS: aprovado, segue para `tarefas/gerar-preview-html.md`.
- FAIL: corrigir a afirmação que se afastou do achado. Nunca ajustar o achado para
  caber no texto.

## Ciclo

```
portão 1 → portão 2 → portão 3
  todos PASS: APROVADO
  algum FAIL: corrigir só o apontado e rodar os 3 de novo
  no máximo 3 ciclos
  3ª reprovação seguida no MESMO portão: parar e mostrar ao usuário o que falha
```

O mesmo agente escreve e revisa, então não existe verificador independente de verdade.
O limite de ciclos evita que ele fique aprovando a si mesmo.

## Depois de publicado

Registrar o post em `conhecimento/historico-posts-publicados.md` (data, arquivo,
assunto, tese, nota). Sem esse registro, o portão 1 do próximo post fica cego.
