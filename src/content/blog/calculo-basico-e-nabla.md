---
title: 'Cálculo do zero: derivadas, integrais e o operador ∇'
description: 'Uma introdução didática a limites, derivação, integração por substituição e por partes, derivadas parciais, gradiente, divergência e rotacional, com exercícios resolvidos.'
pubDate: '2026-11-11'
lang: 'pt-BR'
---

Uma derivada descreve **como algo varia**; uma integral descreve **quanto se acumula**. O símbolo **∇**, chamado **nabla**, organiza as derivadas no espaço. Essas três ideias ajudam a ler desde uma equação de movimento até as equações de Maxwell.

Este guia começa com funções de uma variável e avança até campos em três dimensões. Você só precisa de álgebra básica: potências, frações e substituição de valores. Nas regras trigonométricas, os ângulos são medidos em **radianos**.

## Funções, limites e notação

Uma função associa uma entrada a uma saída. Em **f(x) = x²**, a entrada x = 3 produz f(3) = 9. Em física, a entrada pode ser o tempo: **s(t)** representa uma posição que depende de t.

Um limite pergunta de qual valor uma função se aproxima quando sua entrada se aproxima de um ponto. Por exemplo, **limₕ→₀ (2 + h) = 2**. A notação h → 0 não exige substituir h por zero em todas as etapas: às vezes é preciso simplificar antes.

Isso importa porque a variação média **Δf/Δx** usa um intervalo diferente de zero. A derivada é o limite dessa razão quando o intervalo tende a zero.

| Símbolo | Como ler | O que representa |
| --- | --- | --- |
| Δx | Delta x | Uma diferença finita, x₂ − x₁. |
| f′(x), df/dx | Derivada de f em relação a x | Taxa instantânea de variação. |
| d²f/dx² | Segunda derivada | Taxa de variação da primeira derivada. |
| ∫ f(x) dx | Integral de f em x | Uma família de primitivas. |
| ∂f/∂x | Derivada parcial em x | Variação em x, mantendo as outras variáveis fixas. |

## Derivadas: taxas de variação

> **f′(x) = limₕ→₀ [f(x + h) − f(x)]/h**

Geometricamente, a derivada é a inclinação da reta tangente ao gráfico. Uma derivada positiva indica crescimento local; uma negativa indica decrescimento local. Uma derivada nula em um ponto não garante, sozinha, um máximo ou mínimo: f(x) = x³ tem f′(0) = 0 e continua crescendo.

### Exemplo: derivar x² pela definição

1. Substitua: **f(x + h) = (x + h)² = x² + 2xh + h²**.
2. Subtraia f(x): sobra **2xh + h²**.
3. Divida por h, para h ≠ 0: **2x + h**.
4. Faça h tender a zero: **f′(x) = 2x**.

Em x = 3, a inclinação é 6. Não é necessário repetir o limite em toda conta: as regras de derivação resumem resultados como esse.

### Posição, velocidade e aceleração

Se s(t) é a posição, então **v(t) = ds/dt** e **a(t) = dv/dt = d²s/dt²**. Se t está em segundos e s em metros, as unidades das derivadas são m/s e m/s².

Por exemplo, **s(t) = (2 m/s²)t² + (3 m/s)t + 1 m** produz **v(t) = (4 m/s²)t + 3 m/s** e **a(t) = 4 m/s²**. Nos exemplos puramente matemáticos abaixo, omitimos unidades.

## Regras de derivação

Considere funções deriváveis nos pontos em questão; k é uma constante.

| Função ou operação | Derivada |
| --- | --- |
| k | 0 |
| xⁿ | nxⁿ⁻¹, onde a potência está definida e é derivável |
| f + g | f′ + g′ |
| kf | kf′ |
| fg | f′g + fg′ |
| f/g | (f′g − fg′)/g², com g ≠ 0 |
| f(g(x)) | f′(g(x))g′(x) |
| eˣ | eˣ |
| ln x | 1/x, para x > 0 |
| sen x; cos x | cos x; −sen x |

### Regra da cadeia: de fora para dentro

Para **f(x) = (3x² + 1)⁴**, a função de fora eleva à quarta potência; a de dentro é 3x² + 1. Derive a de fora, preserve a expressão interna e multiplique pela derivada interna:

**f′(x) = 4(3x² + 1)³ × 6x = 24x(3x² + 1)³**.

### Regra do produto

Para **g(x) = xeˣ**, os dois fatores variam. Assim, **g′(x) = 1 × eˣ + x × eˣ = (1 + x)eˣ**. A derivada de um produto não é o produto das derivadas.

## Integrais: acumulação e primitivas

A integral definida soma contribuições cada vez menores em um intervalo. Se f é contínua em [a, b], podemos pensar em uma soma de parcelas **f(xᵢ)Δx**, cujo limite é **∫ₐᵇ f(x) dx**.

No gráfico, essa integral é a área com sinal: trechos abaixo do eixo x contribuem negativamente. Por isso, integrar velocidade fornece **deslocamento**; para obter distância percorrida, integramos o módulo da velocidade.

### Integral indefinida

Uma primitiva F satisfaz F′ = f. Escrevemos:

> **∫ f(x) dx = F(x) + C**

A constante C aparece porque derivar uma constante dá zero. Tanto x² quanto x² + 7 têm derivada 2x. Portanto, **∫ 2x dx = x² + C**.

Regras úteis: **∫ xⁿ dx = xⁿ⁺¹/(n + 1) + C**, para n ≠ −1 em intervalos onde a expressão vale; **∫ (1/x) dx = ln|x| + C**, em intervalos sem zero; **∫ eˣ dx = eˣ + C**. Podemos integrar somas termo a termo e tirar fatores constantes da integral.

### Integral definida e teorema fundamental

Para f contínua em [a, b] e F uma primitiva:

> **∫ₐᵇ f(x) dx = F(b) − F(a)**

Por exemplo, **∫₀² 3x² dx = [x³]₀² = 8 − 0 = 8**. A notação [F(x)]ₐᵇ significa avaliar no limite superior e subtrair a avaliação no inferior. Não acrescentamos C ao resultado definido.

Na outra direção, **d/dx [∫ₐˣ f(t) dt] = f(x)** para f contínua. A letra t é a variável interna da integração; x é o limite superior variável.

## Integração por substituição

A substituição reconhece a regra da cadeia ao contrário. Se uma expressão interna aparece acompanhada de sua derivada, tente chamá-la de u.

### Exemplo: ∫ 2x cos(x²) dx

1. Escolha **u = x²**, então **du = 2x dx**.
2. Reescreva a integral como **∫ cos u du**.
3. Integre: **sen u + C**.
4. Volte à variável original: **sen(x²) + C**.

Confira derivando: d[sen(x²)]/dx = cos(x²) × 2x.

Em uma integral definida, transforme também os limites: **∫₀¹ 2x e^(x²) dx = ∫₀¹ eᵘ du = e − 1**. Aqui, os limites numéricos coincidem por acaso, pois u(0) = 0 e u(1) = 1; isso não acontece sempre.

## Integração por partes

Essa técnica vem da regra do produto. Integrando **(uv)′ = u′v + uv′** e reorganizando:

> **∫ u dv = uv − ∫ v du**

Escolha u para que sua derivada simplifique a conta e dv para que seja possível encontrar v. A meta é obter uma integral mais simples. Nem todo produto pede integração por partes: o exemplo anterior funciona melhor por substituição.

### Exemplo: ∫ xeˣ dx

1. Escolha **u = x** e **dv = eˣ dx**.
2. Calcule **du = dx** e **v = eˣ**.
3. Aplique a fórmula: **∫ xeˣ dx = xeˣ − ∫ eˣ dx**.
4. Resultado: **xeˣ − eˣ + C = (x − 1)eˣ + C**.
5. Verifique: a derivada de (x − 1)eˣ é eˣ + (x − 1)eˣ = xeˣ.

### Exemplo: ∫ ln x dx, com x > 0

Mesmo sem um produto explícito, escreva ln x × 1. Escolha **u = ln x**, **dv = dx**, **du = dx/x** e **v = x**. Então:

**∫ ln x dx = x ln x − ∫ 1 dx = x ln x − x + C**.

Para limites a e b, a versão definida é **∫ₐᵇ u(x)v′(x) dx = [u(x)v(x)]ₐᵇ − ∫ₐᵇ v(x)u′(x) dx**. Não esqueça o termo avaliado nas duas extremidades.

*Para aprofundar a técnica: [OpenStax — Integração por partes](https://openstax.org/books/calculus-volume-2/pages/3-1-integration-by-parts).*

## Derivadas parciais e campos

Uma temperatura pode depender de três coordenadas: T(x, y, z). Isso é um **campo escalar**, que associa um número a cada ponto. Um campo de velocidades **F(x, y, z) = (Fₓ, Fᵧ, F_z)** associa um vetor a cada ponto.

Para derivar parcialmente em x, mantenha y e z constantes. Por exemplo, para **f(x, y, z) = x²y + 3z**:

- **∂f/∂x = 2xy**: y funciona como coeficiente constante.
- **∂f/∂y = x²**: x² fica constante e a derivada de y é 1.
- **∂f/∂z = 3**: x²y não varia com z.

A derivada parcial considera uma direção por vez. Se todas as coordenadas dependem do tempo, a regra da cadeia fornece a variação ao longo da trajetória, para f diferenciável:

**df/dt = (∂f/∂x)(dx/dt) + (∂f/∂y)(dy/dt) + (∂f/∂z)(dz/dt)**.

Se f também depende explicitamente de t, acrescente **∂f/∂t**. Portanto, d/dt e ∂/∂t não significam automaticamente a mesma coisa.

## O operador nabla ∇

Em coordenadas cartesianas, escrevemos formalmente:

> **∇ = (∂/∂x, ∂/∂y, ∂/∂z)**

Nabla é um **operador diferencial**, não um número nem um vetor comum de valores. Ele precisa atuar em uma função ou campo. O símbolo ao lado — nenhum, ponto ou cruz — determina a operação.

| Expressão | Entrada → saída | Pergunta que responde |
| --- | --- | --- |
| ∇f: gradiente | Escalar → vetor | Em que direção f cresce mais rapidamente? |
| ∇ · F: divergência | Vetor → escalar | Há fluxo líquido saindo de uma pequena região, por unidade de volume? |
| ∇ × F: rotacional | Vetor → vetor, em 3D | Qual é a tendência local de circulação? |
| ∇²f: laplaciano | Escalar → escalar | Qual é a soma das curvaturas nas direções coordenadas? |

### Gradiente: direção de crescimento

**∇f = (∂f/∂x, ∂f/∂y, ∂f/∂z)**.

Para **f = x² + y² + z²**, temos **∇f = (2x, 2y, 2z)**. Em (1, 2, 0), o gradiente é (2, 4, 0). Ele aponta na direção de maior crescimento; seu módulo indica a maior taxa de crescimento por unidade de distância. Para uma direção unitária n, a derivada direcional é **∇f · n**.

Se ∇f = 0, não há uma direção de crescimento de primeira ordem indicada pelo gradiente naquele ponto; isso não basta para concluir que existe um máximo ou mínimo.

### Divergência: saldo local de fluxo

**∇ · F = ∂Fₓ/∂x + ∂Fᵧ/∂y + ∂F_z/∂z**.

Para **F = (x, y, z)**, a divergência é **1 + 1 + 1 = 3**. Para **F = (−y, x, 0)**, ela é **0**. No segundo caso há circulação, mas nenhum saldo local de fluxo para fora. Divergência zero não significa campo zero.

### Rotacional: circulação local

**∇ × F = (∂F_z/∂y − ∂Fᵧ/∂z, ∂Fₓ/∂z − ∂F_z/∂x, ∂Fᵧ/∂x − ∂Fₓ/∂y)**.

Para **F = (−y, x, 0)**, as duas primeiras componentes são zero. A terceira é **∂x/∂x − ∂(−y)/∂y = 1 − (−1) = 2**. Portanto, **∇ × F = (0, 0, 2)**, orientado no sentido +z pela regra da mão direita.

Em um campo de velocidades, imagine uma pequena roda de pás: o rotacional descreve a tendência local de giro. Linhas curvas, por si só, não garantem rotacional diferente de zero.

### Laplaciano: segundas derivadas no espaço

**∇²f = ∇ · (∇f) = ∂²f/∂x² + ∂²f/∂y² + ∂²f/∂z²**.

Para **f = x² + y² + z²**, resulta **∇²f = 2 + 2 + 2 = 6**. O símbolo ∇² não indica elevar o valor de f ao quadrado. Aplicado a um campo vetorial em coordenadas cartesianas, o laplaciano atua em cada componente.

As fórmulas desta seção são cartesianas. Em coordenadas polares, cilíndricas ou esféricas, os fatores geométricos mudam as expressões; não basta trocar os nomes das variáveis.

*Aprofundamento: [OpenStax — Gradiente](https://openstax.org/books/calculus-volume-3/pages/4-6-directional-derivatives-and-the-gradient) e [Divergência e rotacional](https://openstax.org/books/calculus-volume-3/pages/6-5-divergence-and-curl).*

## Conexão com a física

Agora podemos ler algumas equações do [guia de relatividade](/blog/relatividade/):

- **∇ · E = ρ/ε₀:** relaciona a divergência do campo elétrico à densidade de carga. O lado esquerdo é um escalar.
- **∇ × E = −∂B/∂t:** relaciona a circulação local de E à variação temporal de B. Os dois lados são vetores.
- **∇²E − (1/c²)∂²E/∂t² = 0:** equilibra segundas derivadas espaciais e temporais de uma onda eletromagnética no vácuo sem cargas nem correntes.

Integrais também aparecem: em uma dimensão, **Δs = ∫ₜ₁ᵗ₂ v(t) dt** e **W = ∫ₓ₁ˣ₂ Fₓ(x) dx**. No primeiro caso acumulamos deslocamento; no segundo, trabalho ao longo do eixo x.

Como próximo passo, integrais de linha, superfície e volume generalizam a acumulação. Sob condições de regularidade e orientação adequadas, o teorema da divergência liga o fluxo por uma superfície fechada à integral da divergência no volume; o teorema de Stokes liga a circulação em uma curva fechada ao fluxo do rotacional pela superfície que a curva delimita.

## Exercícios com resolução

Tente primeiro. Abra cada resposta para conferir a técnica e os sinais.

### 1. Derivação de polinômios

Derive f(x) = 4x³ − 2x² + 5x − 7 e encontre f′(2).

<details>
<summary>Ver resolução comentada</summary>

Pela regra da potência, **f′(x) = 12x² − 4x + 5**. Avaliando em x = 2: **48 − 8 + 5 = 45**. A constante −7 desaparece na derivação.

</details>

### 2. Regra da cadeia

Derive g(x) = (2x + 1)³.

<details>
<summary>Ver resolução comentada</summary>

A função externa é a potência cúbica; a interna tem derivada 2. Assim, **g′(x) = 3(2x + 1)² × 2 = 6(2x + 1)²**. Esquecer o fator 2 é esquecer a regra da cadeia.

</details>

### 3. Integral definida e sinal

Calcule ∫₋₁¹ x dx. Esse resultado é a área geométrica total entre o gráfico e o eixo x?

<details>
<summary>Ver resolução comentada</summary>

Uma primitiva é x²/2. Logo, **[x²/2]₋₁¹ = 1/2 − 1/2 = 0**. As contribuições negativa e positiva se cancelam. A área geométrica é **∫₋₁¹ |x| dx = 1**, soma das áreas de dois triângulos de área 1/2.

</details>

### 4. Substituição

Calcule ∫ 3x² e^(x³) dx.

<details>
<summary>Ver resolução comentada</summary>

Escolha **u = x³**, de modo que **du = 3x² dx**. A integral vira **∫ eᵘ du = eᵘ + C**. Voltando: **e^(x³) + C**. Derivar o resultado devolve 3x² e^(x³).

</details>

### 5. Integração por partes

Calcule ∫₀¹ xeˣ dx.

<details>
<summary>Ver resolução comentada</summary>

Use u = x e dv = eˣ dx. Então **∫₀¹ xeˣ dx = [xeˣ]₀¹ − ∫₀¹ eˣ dx = e − (e − 1) = 1**. Também é possível avaliar a primitiva (x − 1)eˣ nos dois limites.

</details>

### 6. Derivadas parciais e gradiente

Para f(x, y, z) = x²y + z², calcule ∇f e avalie em (1, 2, 3).

<details>
<summary>Ver resolução comentada</summary>

Derivando uma variável por vez, **∇f = (2xy, x², 2z)**. Em (1, 2, 3), o resultado é **(4, 1, 6)**. A saída é um vetor, não a soma 4 + 1 + 6.

</details>

### 7. Divergência e rotacional

Para F = (−y, x, z), calcule ∇ · F e ∇ × F. Um campo pode ter ambos diferentes de zero?

<details>
<summary>Ver resolução comentada</summary>

A divergência é **0 + 0 + 1 = 1**. O rotacional é **(0, 0, 1 − (−1)) = (0, 0, 2)**. Sim: saldo local de fluxo e circulação local descrevem propriedades diferentes do campo.

</details>

### 8. Laplaciano

Calcule ∇²f para f(x, y, z) = x² + 2y² + 3z².

<details>
<summary>Ver resolução comentada</summary>

As segundas derivadas são **2**, **4** e **6**. Portanto, **∇²f = 12**. Não estamos calculando f² nem o quadrado do módulo do gradiente.

</details>

## Checklist antes de avançar

- Identifique a variável em relação à qual você deriva ou integra.
- Na regra da cadeia, inclua a derivada da função interna.
- Em uma integral indefinida, acrescente C; em uma definida, avalie os limites.
- Na substituição, transforme todo o integrando e, se necessário, os limites.
- Em integração por partes, confira o sinal negativo e o termo uv.
- Antes de usar ∇, identifique se a entrada e a saída são escalares ou vetores.
- Verifique uma primitiva derivando-a e confira as unidades de uma equação física.

[Continuar: relatividade, Maxwell e Lorentz →](/blog/relatividade/)

[← Voltar ao blog](/blog/)
