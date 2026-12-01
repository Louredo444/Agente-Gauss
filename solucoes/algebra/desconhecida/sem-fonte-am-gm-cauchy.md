# Desigualdade AM-GM + Cauchy-Schwarz com Restrição abc=1

**Fonte:** Desconhecida  
**Área:** Álgebra  
**Dificuldade:** 5 — nível intermediário (desigualdade clássica)

## Enunciado

Sejam $a, b, c$ reais positivos com $abc = 1$. Prove que 
$$a^2 + b^2 + c^2 \geq a + b + c.$$

**Link AoPS:** Não disponível.

---

## Lemas Usados

- **AM-GM** (Desigualdade Aritmético-Geométrica via Jensen)
- **Cauchy-Schwarz**
- **Convexidade da exponencial**

---

## Ideia Central

A restrição $abc = 1$ força $a + b + c \geq 3$ pelo AM-GM. Cauchy-Schwarz vincula $a^2 + b^2 + c^2$ a $(a+b+c)^2/3$. O encadeamento final usa a²+b²+c² ≥ s²/3 ≥ s quando s ≥ 3.

---

## Prova

**Defina** $s := a + b + c$.

**Lema 1 (AM-GM via Jensen):** Para $a, b, c > 0$, 
$$\frac{a+b+c}{3} \geq \sqrt[3]{abc}.$$

*Prova:* A função $g(t) = e^t$ é convexa. Pela desigualdade de Jensen,
$$\frac{e^{\ln a} + e^{\ln b} + e^{\ln c}}{3} \geq e^{\frac{\ln a + \ln b + \ln c}{3}} = \sqrt[3]{abc}.$$

*Corolário:* Se $abc = 1$, então $a + b + c \geq 3$.

**Lema 2 (Cauchy-Schwarz):** Para $a, b, c > 0$,
$$3(a^2 + b^2 + c^2) \geq (a + b + c)^2.$$

*Prova:* Equivalente a $(a-b)^2 + (b-c)^2 + (a-c)^2 \geq 0$.

*Corolário:* $a^2 + b^2 + c^2 \geq \frac{(a+b+c)^2}{3}$.

**Lema 3:** Para $s \geq 3$, $\frac{s^2}{3} \geq s$.

*Prova:* Equivale a $s(s - 3) \geq 0$, verdadeiro para $s \geq 3 > 0$.

**Encadeamento:**

1. Pelo Lema 1 com $abc = 1$: $s \geq 3$.
2. Pelo Lema 2: $a^2 + b^2 + c^2 \geq \frac{s^2}{3}$.
3. Pelo Lema 3 e passo 1: $\frac{s^2}{3} \geq s$.

Logo, 
$$a^2 + b^2 + c^2 \geq \frac{s^2}{3} \geq s = a + b + c. \quad \square$$

**Igualdade:** Ocorre se e somente se $a = b = c = 1$.

---

## Veredito do Cauchy

**APROVADO** — Prova logicamente completa, lemas com hipóteses verificadas, encadeamento válido, condição de igualdade corretamente caracterizada.
