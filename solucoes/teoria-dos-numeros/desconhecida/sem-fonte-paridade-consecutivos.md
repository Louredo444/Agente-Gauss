# Problema: n² + n é par para todo inteiro n

**Fonte:** Desconhecida  
**Área:** Teoria dos Números  
**Dificuldade:** 2 — exercício introdutório  

## Enunciado

Prove que $n^2 + n$ é par para todo inteiro $n$.

## Link AoPS

(não disponível)

## Área e Dificuldade

- **Área:** Teoria dos Números (paridade e divisibilidade)
- **Dificuldade:** 2 — exercício introdutório de teoria dos números

## Lemas e Técnicas Utilizadas

- Paridade de inteiros consecutivos
- Divisibilidade por produto
- Fatoração algébrica

## Ideia Central

Fatorar $n^2 + n = n(n+1)$ e observar que, entre dois inteiros consecutivos, um é sempre par. Logo $2$ divide $n(n+1)$ para todo $n$ inteiro.

## Prova Aprovada

**Fatoração:** $n^2 + n = n(n+1)$.

**Lema de Paridades Opostas de Consecutivos:** Para todo $n \in \mathbb{Z}$, entre $n$ e $n+1$ (inteiros consecutivos), exatamente um deles é par.

**Análise por casos:**

**Caso A:** $n$ é par.  
Então $2 \mid n$, logo $2 \mid n(n+1)$.

**Caso B:** $n$ é ímpar.  
Então $n+1$ é par, logo $2 \mid (n+1)$, e portanto $2 \mid n(n+1)$.

**Conclusão:** Em ambos os casos, $2 \mid n(n+1) = n^2 + n$, ou seja, $n^2 + n$ é par.

**Verificação de casos de borda:**
- $n = 0$: $0^2 + 0 = 0$ é par (pois $2 \mid 0$).
- $n = -1$: $(-1)^2 + (-1) = 0$ é par.
- $n < 0$ genérico: fatoração e paridade valem em $\mathbb{Z}$ inteiro.

Portanto, $n^2 + n$ é par para todo inteiro $n$. $\square$

---

**Veredito do Cauchy:** APROVADO (falhas menores apenas — omissões de citação explícita de lemas, sem erro lógico).