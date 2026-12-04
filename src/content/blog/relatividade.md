---
title: 'Relatividade: de Galileu à velocidade da luz'
description: 'Aprenda relatividade especial com transformações de Lorentz, exemplos passo a passo e exercícios com resolução comentada.'
pubDate: '2026-11-11'
lang: 'pt-BR'
---

Como as leis da física se comportam quando mudamos de observador? Essa pergunta conecta a mecânica de Newton ao eletromagnetismo e abre caminho para a relatividade especial.

Este guia parte dos assuntos de **Relatividade — Aula 2**, material do professor Joniel Carlos Francisco Alves dos Santos, e os amplia com os fundamentos da relatividade especial e exercícios. As seções sobre Lorentz e suas consequências são um complemento didático à aula.

### Como estudar este guia

Comece por referenciais e Galileu. Depois, entenda por que a luz exige outra transformação. Estude Lorentz antes de aplicar as fórmulas de tempo e comprimento. Por fim, tente os exercícios sem abrir as resoluções.

**Convenções:** S′ move-se com velocidade constante **V** no sentido positivo de x em relação a S. Os eixos são paralelos e as origens coincidem quando t = t′ = 0. **u** é a velocidade de um objeto; **V** é a velocidade relativa dos referenciais. Nos cálculos, use **c ≈ 3 × 10⁸ m/s** e **1 μs = 10⁻⁶ s**.

**Precisa revisar a matemática?** O guia [Cálculo do zero: derivadas, integrais e o operador ∇](/blog/calculo-basico-e-nabla/) explica as ferramentas usadas aqui, com exemplos e exercícios.

## Princípio da relatividade

Um **referencial inercial** é aquele em que um corpo livre de força resultante permanece em repouso ou em movimento retilíneo uniforme. Um observador que se move com velocidade constante em relação a esse referencial também utiliza um referencial inercial.

O princípio da relatividade afirma que as leis físicas têm a mesma forma para todos esses observadores. Isso não exige que eles meçam a mesma posição, velocidade ou campo elétrico: o que se preserva são as leis que relacionam essas grandezas.

Imagine uma bola lançada verticalmente dentro de um trem em movimento retilíneo uniforme. Para quem está no trem, a trajetória é vertical; para quem está na plataforma, ela também tem uma componente horizontal. Ambos podem descrever o movimento pelas mesmas leis da mecânica clássica.

### Evento, observador e medição

Um **evento** é algo que ocorre em um lugar e em um instante: por exemplo, uma lâmpada acender. Em S, registramos suas coordenadas como (t, x, y, z); em S′, o mesmo evento recebe (t′, x′, y′, z′). Não estamos descrevendo dois acontecimentos diferentes.

Um referencial pode ser imaginado como uma rede de réguas e relógios em repouso entre si, com relógios sincronizados nesse referencial. O instante atribuído a um evento distante considera o tempo de propagação do sinal: **medir quando aconteceu não é simplesmente anotar quando sua imagem chegou aos olhos**.

Uma diferença como Δt = t₂ − t₁ compara dois eventos. Antes de escolher uma fórmula, identifique quais são esses eventos e em qual referencial cada dado foi medido.

## Galileu e a segunda lei de Newton

Considere dois referenciais com eixos paralelos e origens coincidentes em t = 0. Se S′ se move com velocidade constante V ao longo do eixo x de S, a transformação de Galileu é:

**x′ = x − Vt · y′ = y · z′ = z · t′ = t**

Derivando a posição em relação ao tempo, obtemos **v′ₓ = vₓ − V**. Derivando novamente, obtemos **a′ₓ = aₓ**, pois V é constante. As outras componentes da aceleração também permanecem iguais.

Para partículas com forças dependentes apenas das posições relativas, essas posições não mudam com a transformação: **r′ᵢ − r′ⱼ = rᵢ − rⱼ**. Mantendo a massa, a equação **F = ma** conserva sua forma. Essa propriedade é chamada de covariância galileana da segunda lei de Newton, nas condições consideradas.

## Maxwell e a mudança de referencial

As equações de Maxwell relacionam campos elétricos e magnéticos a cargas e correntes. Seu conjunto completo não mantém a mesma forma sob as transformações de Galileu.

Um exemplo ajuda a visualizar por que os campos dependem do observador: um fio idealizado, infinito e uniformemente carregado está em repouso em S. Nesse referencial, ele produz campo elétrico, mas não há corrente nem campo magnético. Para um observador em movimento paralelo ao fio, as cargas estão se movendo: há corrente e também campo magnético.

O exemplo ilustra a relação entre eletricidade, magnetismo e movimento. A diferença entre os campos medidos, por si só, não é uma contradição: precisamos de transformações que preservem as equações e suas previsões. Na relatividade especial, esse papel pertence às transformações de Lorentz.

## A velocidade da luz

No vácuo, sem cargas e correntes, as equações de Maxwell levam a equações de onda para os campos. Para o campo elétrico, podemos escrever:

**∇²E − (1/c²) ∂²E/∂t² = 0**

Existe uma equação equivalente para B. A velocidade de propagação é **c = 1/√(ε₀μ₀)**, aproximadamente **3 × 10⁸ m/s**.

Na composição galileana de velocidades, um observador que acompanha a direção de um feixe com velocidade V encontraria **c′ = c − V**. Isso entra em conflito com a descrição relativística: todos os observadores inerciais medem a mesma velocidade da luz no vácuo.

Para conciliar essa invariância com o princípio da relatividade, é necessário rever a ideia de um tempo universal. A transformação de Galileu continua sendo uma excelente aproximação da transformação de Lorentz quando as velocidades envolvidas são muito menores que c.

## A hipótese do éter

Ondas mecânicas, como o som, precisam de um meio material. Por analogia, propôs-se historicamente que a luz se propagaria em um meio chamado **éter**, cujo repouso definiria um referencial privilegiado.

As tentativas de detectar o movimento da Terra em relação a esse meio não confirmaram as previsões esperadas. A relatividade especial passou a descrever a propagação da luz sem precisar desse referencial privilegiado.

A mudança central é substituir as transformações de Galileu pelas de Lorentz na descrição relativística, preservando o princípio da relatividade e a velocidade da luz no vácuo.

## Transformações de Lorentz

### Os dois postulados

1. As leis da física têm a mesma forma em todos os referenciais inerciais.
2. A velocidade da luz no vácuo é c para todo observador inercial, independentemente do movimento da fonte.

Para manter os dois postulados, espaço e tempo precisam se transformar juntos. Na configuração definida no início do guia, usamos:

> **γ = 1 / √(1 − V²/c²)**  
> **x′ = γ(x − Vt)**  
> **t′ = γ(t − Vx/c²)**  
> **y′ = y; z′ = z**

O símbolo **γ** (gama) é o fator de Lorentz. Ele é adimensional, depende da velocidade relativa e satisfaz γ ≥ 1 para |V| < c. Observe o termo **Vx/c²**: o tempo em S′ depende tanto do tempo quanto da posição em S. Suas unidades são segundos.

| Velocidade relativa | Fator γ | Interpretação |
| --- | --- | --- |
| 0 | 1 | Os referenciais estão em repouso relativo. |
| 0,1c | ≈ 1,005 | Correções pequenas. |
| 0,6c | 1,25 | Efeitos relativísticos relevantes. |
| 0,8c | ≈ 1,667 | Diferenças mais acentuadas. |

Para voltar de S′ a S, troque o sinal da velocidade relativa:

**x = γ(x′ + Vt′)** e **t = γ(t′ + Vx′/c²)**.

As mesmas relações valem para diferenças entre dois eventos: basta substituir x e t por Δx e Δt. Quando |V|/c é muito pequeno e a precisão desejada permite desprezar as correções, recuperamos a descrição galileana.

### De onde vem o fator γ?

Uma derivação curta usa a linearidade das transformações entre referenciais inerciais, a simetria entre eles e a invariância de c. Escreva **x′ = A(x − Vt)** e a relação inversa **x = A(x′ + Vt′)**. A simetria exige o mesmo fator A para velocidades opostas.

Para um pulso que parte da origem na direção +x, temos **x = ct** e **x′ = ct′**. Logo, a primeira relação dá **t′ = A(1 − V/c)t**; a inversa dá **t = A(1 + V/c)t′**. Substituindo uma na outra:

**1 = A²(1 − V²/c²) ⇒ A = γ**.

Escolhemos a raiz positiva para recuperar A = 1 quando V = 0. Substituindo x′ na transformação inversa e isolando t′, obtemos **t′ = γ(t − Vx/c²)**.

### Exemplo: transformar um evento

Uma nave S′ move-se a **V = 0,6c**. Em S, uma lâmpada acende em **x = 900 m** e **t = 5 μs**. Quais são as coordenadas desse evento em S′?

1. Calcule **γ = 1/√(1 − 0,6²) = 1,25**.
2. Converta: **V = 1,8 × 10⁸ m/s** e **t = 5 × 10⁻⁶ s**.
3. Posição: **x′ = 1,25 × (900 − 1,8 × 10⁸ × 5 × 10⁻⁶) = 0 m**.
4. Correção temporal: **Vx/c² = 1,8 μs**.
5. Tempo: **t′ = 1,25 × (5 − 1,8) μs = 4 μs**.

A lâmpada acendeu junto à origem da nave. O evento tem coordenadas (5 μs, 900 m) em S e (4 μs, 0 m) em S′. A transformação inversa devolve os valores originais.

*Fundamentação e aprofundamento: [OpenStax — Transformações de Lorentz](https://openstax.org/books/university-physics-volume-3/pages/5-5-the-lorentz-transformation).*

## Relatividade da simultaneidade

Dois acontecimentos simultâneos em S têm **Δt = 0**. Pela transformação temporal:

**Δt′ = −γVΔx/c²**.

Se estiverem separados ao longo de x e V ≠ 0, em geral não serão simultâneos em S′. Por exemplo: A ocorre em x = 0 e B em x = 600 m, ambos em t = 0. Para V = 0,6c:

**Δt′ = t′B − t′A = −1,25 × (1,8 × 10⁸ × 600)/(9 × 10¹⁶) = −1,5 μs**.

O sinal negativo significa que B acontece antes de A em S′. Isso não é um atraso da imagem: é uma diferença na atribuição de tempos por relógios sincronizados em cada referencial.

## Dilatação do tempo

O **tempo próprio Δτ** é o intervalo registrado por um relógio que acompanha os dois eventos. Para um relógio em repouso em S′, dois de seus tiques ocorrem no mesmo lugar nesse referencial: **Δx′ = 0**. A transformação inversa fornece:

> **Δt = γΔτ**

Se o relógio de uma nave a 0,6c registra 4 s entre dois tiques, a rede de relógios de S atribui **1,25 × 4 = 5 s** ao intervalo. A frase “o relógio em movimento anda mais devagar” compara essas medições; quem acompanha o relógio percebe seu funcionamento normal.

### Um relógio de luz como intuição

Imagine dois espelhos separados verticalmente por uma distância h, em uma nave que se move horizontalmente. Um pulso vai de um espelho ao outro e retorna. Na nave, **Δτ = 2h/c**. Em S, a luz percorre trajetórias diagonais, enquanto os espelhos avançam.

Para metade do percurso, Pitágoras dá **(cΔt/2)² = h² + (VΔt/2)²**. Ao isolar Δt e usar 2h/c = Δτ, surge **Δt = γΔτ**. O trajeto é maior em S e a velocidade da luz continua sendo c.

**Cuidado:** não aplique essa fórmula a qualquer par de eventos sem verificar o tempo próprio. Para dois eventos em posições arbitrárias, use a transformação completa. A reciprocidade entre relógios inerciais em movimento se concilia pela relatividade da simultaneidade; comparações com reencontro exigem analisar as trajetórias completas.

## Contração do comprimento

O **comprimento próprio L₀** é medido no referencial de repouso do objeto. Em outro referencial, o comprimento paralelo ao movimento é:

> **L = L₀/γ**

Uma nave de comprimento próprio 100 m, viajando a 0,6c, tem comprimento **100/1,25 = 80 m** em S. Essa medição exige registrar as posições das duas extremidades **no mesmo instante em S**.

Para entender a condição, aplique Lorentz aos dois eventos de medição: **Δx′ = γ(Δx − VΔt)**. Como Δt = 0, Δx = L e as extremidades estão em repouso em S′, temos **L₀ = γL**.

A contração ocorre na direção do movimento; as dimensões transversais não mudam nesse caso. Trata-se de uma medida por coordenadas, que não deve ser confundida com a aparência em uma fotografia.

*Leitura complementar sobre simultaneidade e medições: [TU Delft — Comprimento e tempo](https://interactivetextbooks.tudelft.nl/classical-mechanics-and-special-relativity/content/ChX7_SpecialRelaFirstImplications.html) e [Einstein Online — Espaço e tempo](https://www.einstein-online.info/en/relativity_space_time/).*

## Composição relativística de velocidades

Para um objeto que se move ao longo de x, use **u = Δx/Δt** e **u′ = Δx′/Δt′**. Dividindo as transformações de Lorentz, obtemos:

> **u′ = (u − V)/(1 − uV/c²)**  
> **u = (u′ + V)/(1 + u′V/c²)**

Um projétil lançado a u′ = 0,7c por uma nave que viaja a V = 0,6c, no mesmo sentido, tem velocidade em S:

**u = (0,7c + 0,6c)/(1 + 0,7 × 0,6) = 1,3c/1,42 ≈ 0,915c**.

A soma clássica daria 1,3c. O denominador relativístico evita esse resultado. Se u′ = c, a segunda fórmula devolve exatamente u = c. Para velocidades muito menores que c, o denominador aproxima-se de 1.

*Derivação e exemplos: [OpenStax — Transformação de velocidades](https://openstax.org/books/university-physics-volume-3/pages/5-6-relativistic-velocity-transformation).*

## Intervalo do espaço-tempo e causalidade

As coordenadas variam, mas a combinação abaixo é invariante sob Lorentz. Aqui escolhemos a convenção de sinais com o termo temporal positivo:

**Δs² = c²Δt² − Δx² − Δy² − Δz²**.

- **Δs² > 0 — tipo tempo:** os eventos podem ser ligados por um corpo com velocidade inferior a c. Existe um referencial em que ocorrem no mesmo lugar; nesse caso, **Δs² = c²Δτ²**.
- **Δs² = 0 — tipo luz:** os eventos podem ser ligados por um sinal luminoso no vácuo.
- **Δs² < 0 — tipo espaço:** nenhum sinal com velocidade até c consegue ligar os eventos. A ordem temporal pode mudar entre referenciais.

A troca de ordem no exemplo da simultaneidade não viola a causalidade: aqueles eventos têm separação do tipo espaço. Para eventos ligados causalmente por sinais futuros com velocidade até c, os referenciais inerciais preservam a ordem de causa e efeito.

## O experimento de Fizeau

Em 1849, Fizeau utilizou uma roda dentada e um espelho distante para medir a velocidade da luz. O feixe atravessava um vão da roda, percorria o caminho até o espelho e voltava. Durante esse intervalo, a roda girava, permitindo ou bloqueando o retorno da luz.

No exemplo do material, a roda tem **720 dentes**, o espelho fica a **8,63 km** e a frequência de rotação é **25,2 voltas por segundo**. Para a condição de retorno por um vão adjacente, o tempo corresponde ao giro de um passo completo entre vãos:

1. **Tempo de viagem:** Δt = 1/(720 × 25,2) ≈ 5,51 × 10⁻⁵ s.
2. **Percurso de ida e volta:** d = 2 × 8,63 km = 17.260 m.
3. **Velocidade estimada:** v = d/Δt ≈ 3,13 × 10⁸ m/s.

O resultado fica cerca de 4,5% acima do valor moderno, uma diferença de aproximadamente 5%, como indica a aula. É essencial distinguir essa condição de transmissão pela roda da primeira extinção, que corresponde ao deslocamento de um vão até o dente vizinho.

## Exercícios com resolução

Use c = 3 × 10⁸ m/s. Em cada questão, anote os referenciais, as unidades, os eventos e a condição que permite escolher a fórmula. As respostas ficam recolhidas para você tentar primeiro.

### 1. Conceitos essenciais · Básico

Dois observadores inerciais precisam concordar sobre a velocidade de uma bola? E sobre a velocidade de um pulso luminoso no vácuo? Explique o que significa dizer que as leis têm a mesma forma.

<details>
<summary>Ver resolução comentada</summary>

Eles podem medir velocidades diferentes para a bola: movimento é relativo ao referencial. Para a luz no vácuo, ambos medem c. Preservar a forma das leis significa que as relações físicas continuam válidas com as grandezas medidas em cada referencial, e não que todas essas grandezas tenham valores iguais.

</details>

### 2. Fator de Lorentz · Básico

Calcule γ para V = 0,8c. Um fator γ = 0,8 seria possível para dois referenciais inerciais nessa configuração?

<details>
<summary>Ver resolução comentada</summary>

**γ = 1/√(1 − 0,8²) = 1/√0,36 = 5/3 ≈ 1,667**. Como a raiz no denominador está entre 0 e 1 para |V| < c, γ nunca é menor que 1. Um resultado 0,8 indica erro na aplicação da fórmula.

</details>

### 3. Coordenadas de um evento · Intermediário

S′ move-se a 0,6c em relação a S. Um evento ocorre em x = 600 m e t = 4 μs. Determine x′ e t′ e confira o resultado pela transformação inversa.

<details>
<summary>Ver resolução comentada</summary>

1. **γ = 1,25** e **Vt = 1,8 × 10⁸ × 4 × 10⁻⁶ = 720 m**.
2. **x′ = 1,25(600 − 720) = −150 m**. O evento está atrás da origem de S′.
3. **Vx/c² = 1,2 μs**, então **t′ = 1,25(4 − 1,2) = 3,5 μs**.
4. Inversa espacial: **x = 1,25(−150 + 630) = 600 m**.
5. Inversa temporal: **Vx′/c² = −0,3 μs**, logo **t = 1,25(3,5 − 0,3) = 4 μs**.

</details>

### 4. Um relógio na nave · Intermediário

Um relógio em repouso em uma nave registra 6 μs entre dois tiques. A nave viaja a 0,8c em relação à Terra. Qual é o intervalo atribuído ao par de tiques no referencial terrestre?

<details>
<summary>Ver resolução comentada</summary>

Os tiques ocorrem no mesmo lugar na nave: **Δτ = 6 μs** é o tempo próprio. Como **γ = 5/3**, temos **Δt = γΔτ = 10 μs**. No referencial terrestre, a nave percorre **VΔt = 2.400 m** entre esses tiques; eles não ocorrem no mesmo lugar na Terra.

</details>

### 5. Medir uma nave · Intermediário

Uma nave tem comprimento próprio de 150 m e passa pela Terra a 0,8c. Qual é seu comprimento no referencial terrestre? Que condição deve ser respeitada ao registrar as extremidades?

<details>
<summary>Ver resolução comentada</summary>

**L = L₀/γ = 150/(5/3) = 90 m**. As posições da frente e da traseira precisam ser registradas simultaneamente no referencial terrestre. Usar posições medidas em instantes diferentes mistura o comprimento com o deslocamento da nave.

</details>

### 6. Eventos simultâneos · Intermediário

Em S, A ocorre em x = 0 e B em x = 300 m, ambos em t = 0. Para S′ a 0,8c, calcule Δt′ = t′B − t′A. Qual ocorre primeiro em S′?

<details>
<summary>Ver resolução comentada</summary>

Como **Δt = 0**, usamos **Δt′ = −γVΔx/c²**. Substituindo: **Δt′ = −(5/3) × (2,4 × 10⁸ × 300)/(9 × 10¹⁶) ≈ −1,333 μs**. B ocorre primeiro em S′. A separação em S tem **Δs² = −300² = −90.000 m²**, do tipo espaço: um evento não pode causar o outro por um sinal com velocidade até c.

</details>

### 7. Luz e composição de velocidades · Intermediário

Uma nave a 0,8c lança um objeto a 0,6c em seu próprio referencial, no mesmo sentido. Qual é a velocidade do objeto em S? E se ela emitir um pulso luminoso nesse sentido?

<details>
<summary>Ver resolução comentada</summary>

Para o objeto: **u = (0,6c + 0,8c)/(1 + 0,6 × 0,8) = 1,4c/1,48 ≈ 0,946c**. Para a luz: **u = (c + 0,8c)/(1 + 0,8) = c**. O resultado respeita a invariância da velocidade da luz, mesmo com a fonte em movimento.

</details>

### 8. Verificação pelo intervalo · Desafio

Dois eventos têm Δt = 5 μs e Δx = 900 m em S, com Δy = Δz = 0. Calcule o intervalo, o tempo próprio e as diferenças de coordenadas em S′ a 0,6c. Confira a invariância.

<details>
<summary>Ver resolução comentada</summary>

1. **cΔt = 1.500 m**, portanto **Δs² = 1.500² − 900² = 1.440.000 m²**, do tipo tempo.
2. **Δτ = √(Δs²)/c = 1.200/(3 × 10⁸) = 4 μs**.
3. **Δx′ = 1,25(900 − 900) = 0 m** e **Δt′ = 1,25(5 − 1,8) = 4 μs**.
4. Em S′: **Δs′² = (c × 4 μs)² − 0² = 1.440.000 m²**. O intervalo é o mesmo. Como Δx′ = 0, S′ é justamente o referencial em que esses eventos acontecem no mesmo lugar.

</details>

### Erros comuns para conferir

- Misturar μs com segundos ou esquecer de elevar c ao quadrado.
- Trocar a velocidade do objeto u pela velocidade relativa V.
- Multiplicar o comprimento próprio por γ, em vez de dividir.
- Aplicar dilatação do tempo sem identificar um relógio que acompanha os dois eventos.
- Confundir simultaneidade das medições com chegada simultânea de imagens.
- Usar os sinais da transformação inversa na transformação de S para S′.

## Para revisar

- As leis físicas têm a mesma forma em todos os referenciais inerciais.
- A transformação de Galileu preserva a mecânica newtoniana nas condições discutidas, mas não o conjunto completo das equações de Maxwell.
- A velocidade da luz no vácuo é a mesma para todos os observadores inerciais.
- A relatividade especial usa as transformações de Lorentz; a descrição galileana permanece útil no limite de baixas velocidades.
- O tempo próprio acompanha um relógio; o comprimento próprio é medido no repouso do objeto.
- Medir o comprimento de um objeto em movimento exige simultaneidade no referencial da medição.
- O intervalo do espaço-tempo permite conferir os cálculos e classificar relações causais.

**Material de base:** *Relatividade — Aula 2*, Prof. Joniel Carlos Francisco Alves dos Santos, PDF fornecido pelo usuário, páginas 2–7. Texto de estudo reescrito a partir dos temas da aula.

**Referências indicadas no material:** R. M. Eisberg, *Fundamentos da física moderna* (1979); F. Caruso e V. Oguri, *Física moderna – origens clássicas e fundamentos quânticos* (2006); A. P. French, *Special relativity* (1968).

[← Voltar ao blog](/blog/#relatividade)
