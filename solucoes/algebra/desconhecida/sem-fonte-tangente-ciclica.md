# Desigualdade Cíclica: Tangente em $\frac{1}{x^2+1}$

**Fonte:** Desconhecida  
**Área:** Álgebra  
**Dificuldade:** 6–7 (OBM N3 / IMO Shortlist)  

---

## Enunciado

Sejam $a, b, c$ reais positivos com $a+b+c=3$. Prove que
$$\frac{a}{b^2+1} + \frac{b}{c^2+1} + \frac{c}{a^2+1} \geq \frac{3}{2}.$$

---

## Lemas Utilizados

1. **Lema da Tangente (Linearização):** $\frac{1}{x^2+1} \geq \frac{2-x}{2}$ para $x > 0$.
2. **Identidade Clássica:** $(a-b)^2+(b-c)^2+(c-a)^2 \ge 0 \Rightarrow a^2+b^2+c^2 \ge ab+bc+ca$.
3. **Cota AM-QM:** $(a+b+c)^2 \ge 3(ab+bc+ca)$ quando $a+b+c=3$.

---

## Ideia Central

Tangenciar cada fração $\frac{t}{s^2+1}$ por uma reta linear em $s$ via o Lema Central. Multiplicar por $a,b,c > 0$ e somar ciclicamente reduz a expressão simétrica a uma cota em $ab+bc+ca$, que é limitada por 3 usando a restrição $a+b+c=3$.

---

## Prova Completa

### Ponto Crítico

No ponto $a=b=c=1$: cada parcela vale $\frac{1}{1+1}=\frac{1}{2}$, soma $= \frac{3}{2}$. É o ponto de igualdade.

### Lema Central

**Lema.** Para $x > 0$,
$$\frac{1}{x^2+1} \;\ge\; \frac{2-x}{2}. \quad (*)$$

**Demonstração.** $(*)$ é equivalente a $\frac{1}{x^2+1} - \frac{2-x}{2} \ge 0$, i.e.,
$$\frac{2 - (2-x)(x^2+1)}{2(x^2+1)} \ge 0.$$

Numerador:
$$2 - (2-x)(x^2+1) = 2 - 2x^2 - 2 + x^3 + x = x^3 - 2x^2 + x = x(x-1)^2 \ge 0 \quad \text{para } x > 0.$$

Denominador: $2(x^2+1) > 0$. Logo $(*)$ vale com igualdade sse $x=1$. $\blacksquare$

### Demonstração Principal

**Passo 1.** Aplique o Lema Central com $x = b$, $x = c$, $x = a$ respectivamente:
$$\frac{1}{b^2+1} \ge \frac{2-b}{2}, \quad \frac{1}{c^2+1} \ge \frac{2-c}{2}, \quad \frac{1}{a^2+1} \ge \frac{2-a}{2}.$$

**Passo 2.** Multiplique cada desigualdade por $a, b, c > 0$ respectivamente:
$$\frac{a}{b^2+1} \ge \frac{a(2-b)}{2}, \quad \frac{b}{c^2+1} \ge \frac{b(2-c)}{2}, \quad \frac{c}{a^2+1} \ge \frac{c(2-a)}{2}.$$

**Passo 3.** Some as três:
$$\frac{a}{b^2+1}+\frac{b}{c^2+1}+\frac{c}{a^2+1} \;\ge\; \frac{1}{2}\bigl[a(2-b)+b(2-c)+c(2-a)\bigr].$$

**Passo 4.** Expanda o lado direito:
$$a(2-b)+b(2-c)+c(2-a) = 2a - ab + 2b - bc + 2c - ca = 2(a+b+c) - (ab+bc+ca).$$

**Passo 5.** Use $a+b+c = 3$:
$$= 6 - (ab+bc+ca).$$

**Passo 6.** Cote $ab+bc+ca$ por cima. Da desigualdade $(a-b)^2+(b-c)^2+(c-a)^2 \ge 0$,
$$a^2+b^2+c^2 \ge ab+bc+ca.$$

Portanto
$$(a+b+c)^2 = a^2+b^2+c^2+2(ab+bc+ca) \ge 3(ab+bc+ca),$$
logo
$$9 = (a+b+c)^2 \ge 3(ab+bc+ca) \implies ab+bc+ca \le 3.$$

**Passo 7.** Portanto
$$\frac{1}{2}[6-(ab+bc+ca)] \ge \frac{1}{2}(6-3) = \frac{3}{2}.$$

**Conclusão:**
$$\frac{a}{b^2+1}+\frac{b}{c^2+1}+\frac{c}{a^2+1} \ge \frac{3}{2}. \qquad \blacksquare$$

---

## Condição de Igualdade

Igualdade ocorre sse:
- No Lema Central, $b=1$, $c=1$, $a=1$ simultaneamente.
- Em $ab+bc+ca=3$ com $a+b+c=3$, o que requer $a=b=c$.

O único ponto é $a=b=c=1$, onde a soma vale exatamente $\frac{3}{2}$.

---

## Veredito

✅ **APROVADO** pelo Cauchy  
Prova completa, rigorosa, sem lacunas. Lema Central é demonstrado algebricamente de forma elementar; cota em $ab+bc+ca$ segue de identidades clássicas bem conhecidas.