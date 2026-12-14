# Fundamentação Teórica e Modelagem — Bancada do Pêndulo Invertido Rotativo

O pêndulo invertido rotativo constitui uma planta eletromecânica clássica de referência no estudo de engenharia de controle, caracterizada por sua dinâmica não linear e por sua instabilidade intrínseca em malha aberta no ponto de equilíbrio superior. Na presente documentação, consolidam-se os aspectos físicos da bancada experimental, os parâmetros a serem levantados em laboratório e a formulação simbólica da dinâmica do sistema, tomando como referência a modelagem analítica disponibilizada em [`pendulo_invertido_controle.pdf`](artigo/pendulo_invertido_controle.pdf) (*Massachusetts Institute of Technology — 2.004 Dynamics and Control II, Problem Set #10*, 2007).

O objetivo deste material é fornecer o embasamento teórico comum para o estudo e o projeto de controladores na disciplina, mantendo a concepção da estratégia de controle, a arquitetura de software, o firmware embarcado e a telemetria sob responsabilidade individual de cada aluno ou equipe.

---

## 1. Descrição Física da Bancada Experimental

A bancada experimental é composta por um braço horizontal acionado diretamente por um motor de passo bipolar NEMA 14 modelo `17PM-K` ([ficha técnica](../datasheets/Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf)), comandado por um driver de micropasso `A4988` ([ficha técnica](../datasheets/Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf)). Na extremidade do braço, encontra-se acoplado um encoder óptico incremental `E38S6G5-600B-G24N` ([ficha técnica](../datasheets/Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf)), responsável pela medição do deslocamento angular da haste ($\theta$).

As Figuras 1, 2 e 3 ilustram, respectivamente, a haste em equilíbrio vertical superior, a vista geral da bancada experimental e o arranjo eletrônico baseado em microcontrolador ESP32 com shield `A4988`. A Figura 4 apresenta o detalhamento construtivo da montagem mecânica e dos componentes principais.

**Figura 1** — Haste em equilíbrio superior ($180^\circ$), **Figura 2** — Bancada experimental completa e **Figura 3** — Eletrônica de controle (ESP32 e shield `A4988`)

| Figura 1 — Haste equilibrada ($180^\circ$) | Figura 2 — Bancada experimental | Figura 3 — Eletrônica (ESP32 + `A4988`) |
| :---: | :---: | :---: |
| ![Haste equilibrada no topo](../assets/img/pendulo_equilibrado.jpeg) | ![Bancada experimental completa](../assets/img/bancada.jpeg) | ![Eletrônica ESP32 e Shield A4988](../assets/img/esp32_shield.jpeg) |

*Fonte: Acervo fotográfico original produzido no repositório [AndersonCSM/control_systems](https://github.com/AndersonCSM/control_systems).*

**Figura 4** — Detalhamento construtivo da montagem, do motor de passo, do encoder óptico e do driver `A4988`

![Detalhamento construtivo da bancada e componentes](../assets/img/galeria_prototipo.jpg)

*Fonte: Elaborado por Stheffany da Câmara Guilhermino no repositório [cstherg/pendulo-invertido-esp32](https://github.com/cstherg/pendulo-invertido-esp32).*

---

## 2. Parâmetros Físicos da Planta

Antes da obtenção numérica do modelo matemático, cada equipe deve realizar o levantamento experimental das grandezas geométricas e inerciais da haste em unidades do Sistema Internacional (SI), bem como conferir as especificações nominais dos transdutores e atuadores em suas respectivas fichas técnicas. A Tabela 1 sintetiza os parâmetros necessários para a caracterização da planta.

**Tabela 1** — Parâmetros físicos e especificações de instrumentação da bancada experimental

| Grandeza | Símbolo | Valor / Procedimento | Unidade | Referência |
| :--- | :---: | :---: | :---: | :--- |
| Massa do pêndulo | $m$ | Medir em laboratório | $\text{kg}$ | Levantamento experimental |
| Comprimento da haste até o centro de gravidade | $l$ | Medir em laboratório | $\text{m}$ | Levantamento experimental |
| Aceleração da gravidade | $g$ | $9,81$ | $\text{m/s}^2$ | Constante padrão |
| Momento de inércia da haste ($J = ml^2$) | $J$ | Calcular a partir de $m$ e $l$ | $\text{kg}\cdot\text{m}^2$ | Modelagem analítica |
| Resolução angular do encoder (quadratura $4\times$) | $\Delta \theta_{\min}$ | $0,15^\circ$ ($2400\text{ CPR}$) | grau/pulso | [Ficha Técnica — Encoder](../datasheets/Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf) |
| Resolução do atuador (micropasso $1/16$) | — | $3200$ | passos/volta | [Ficha Técnica — Driver `A4988`](../datasheets/Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf) e [Motor NEMA 14](../datasheets/Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf) |

*Fonte: Elaborado pelos autores com base na instrumentação da bancada e nas fichas técnicas dos componentes em [`datasheets/`](../datasheets/README.md).*

---

## 3. Modelagem Matemática Simplificada (SISO — Equilíbrio Superior)

Seguindo a formulação apresentada em [`pendulo_invertido_controle.pdf`](artigo/pendulo_invertido_controle.pdf), modela-se inicialmente a dinâmica angular da haste em torno do ponto de equilíbrio instável superior ($180^\circ$) como um sistema de entrada única e saída única (SISO). Adota-se uma haste rígida de comprimento $l$, massa desprezível ao longo do corpo e massa concentrada $m$ em sua extremidade, submetida a um torque externo equivalente $\tau(t)$ aplicado na articulação.

Pelo balanço de torques decorrente da Segunda Lei de Newton para rotação ($\sum \tau = J\ddot{\theta}$), no ponto de equilíbrio superior o torque gravitacional atua no mesmo sentido do desvio angular $\theta(t)$:

$$J\ddot{\theta}(t) = mgl\sin(\theta(t)) + \tau(t)$$

em que:
* $J = ml^2$ representa o momento de inércia da massa concentrada em relação ao eixo de rotação ($\text{kg}\cdot\text{m}^2$);
* $\theta(t)$ denota o desvio angular em relação à vertical superior ($\theta = 0\text{ rad}$ no topo, correspondente a $180^\circ$ em relação à posição pendente de repouso);
* $\tau(t)$ corresponde ao torque de controle aplicado no eixo ($\text{N}\cdot\text{m}$).

### 3.1. Linearização em torno do Ponto de Operação ($\theta \approx 0$)

Para pequenos desvios angulares nas proximidades da vertical superior, adota-se a aproximação linear $\sin(\theta(t)) \approx \theta(t)$, resultando na equação diferencial ordinária linear invariante no tempo:

$$ml^2\ddot{\theta}(t) - mgl\theta(t) = \tau(t)$$

### 3.2. Função de Transferência em Malha Aberta

Aplicando a Transformada de Laplace com condições iniciais nulas ($\theta(0) = 0$ e $\dot{\theta}(0) = 0$), obtém-se a relação algébrica no domínio da frequência complexa $s$:

$$(ml^2 s^2 - mgl)\Theta(s) = T(s)$$

Isolando a razão entre a saída angular $\Theta(s)$ e o torque de entrada $T(s)$, chega-se à função de transferência simbólica da planta em malha aberta:

$$G(s) = \frac{\Theta(s)}{T(s)} = \frac{\frac{1}{J}}{s^2 - \frac{g}{l}} = \frac{\frac{1}{ml^2}}{s^2 - \frac{g}{l}}$$

A partir dos valores de $m$ e $l$ medidos em laboratório (Tabela 1), cada equipe deve substituir $J = ml^2$ e $g/l$ em unidades do SI para obter o modelo numérico correspondente à sua montagem.

### 3.3. Análise de Estabilidade em Malha Aberta

Os polos de malha aberta da planta linearizada são determinados pelas raízes do polinômio característico do denominador:

$$s^2 - \frac{g}{l} = 0 \implies p_{1,2} = \pm\sqrt{\frac{g}{l}}$$

* **$p_1 = +\sqrt{\dfrac{g}{l}}$:** polo real localizado no semiplano direito (SPD), o que caracteriza a planta como **intrinsecamente instável** em malha aberta no ponto de equilíbrio superior.
* **$p_2 = -\sqrt{\dfrac{g}{l}}$:** polo real simétrico localizado no semiplano esquerdo (SPE).

Em virtude da presença do polo no semiplano direito, qualquer perturbação inicial provoca o crescimento exponencial do desvio angular $\theta(t)$, tornando indispensável o emprego de controle em malha fechada capaz de alocar todos os polos resultantes no semiplano esquerdo. Uma discussão complementar sobre o comportamento em malha fechada e a análise pelo Lugar Geométrico das Raízes encontra-se disponível em [`pendulo_invertido_controle.pdf`](artigo/pendulo_invertido_controle.pdf).

---

## 4. Dinâmica Acoplada do Pêndulo Rotativo e Fase Não-Mínima

Na bancada física, o torque sobre a haste decorre da aceleração do braço horizontal acionado pelo motor de passo. Assim, além da coordenada angular da haste ($\theta$), o sistema real apresenta uma segunda coordenada correspondente ao deslocamento angular do braço ($\phi$), conferindo à planta as seguintes propriedades dinâmicas:

1. **Sistema Subatuado:** existem dois graus de liberdade ($\phi$ e $\theta$), porém apenas um atuador disponível (motor de passo acoplado ao eixo do braço).
2. **Dinâmica de Fase Não-Mínima:** para deslocar o braço horizontal em determinada direção preservando o equilíbrio da haste, o atuador precisa inicialmente acelerar brevemente no sentido oposto, inclinando a haste antes de acompanhá-la. Tal comportamento impõe restrições intrínsecas de largura de banda e estabilidade.
3. **Deriva do Braço:** uma lei de controle baseada exclusivamente na realimentação de $\theta(t)$ pode estabilizar a haste localmente, mas, sem algum mecanismo de restrição ou regulação sobre o movimento do braço, pequenas assimetrias mecânicas ou erros de referência angular tendem a induzir deriva contínua até o limite físico do cabeamento.

---

## 5. Considerações Práticas de Atuação e Integração na Bancada

Na transposição de um projeto analítico para o ambiente embarcado no microcontrolador ESP32, devem ser observados aspectos físicos diretamente associados aos componentes da bancada:

1. **Interface de Controle e Motor de Passo:** o driver `A4988` ([ficha técnica](../datasheets/Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf)) aciona o motor NEMA 14 `17PM-K` ([ficha técnica](../datasheets/Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf)) por meio da frequência de pulsos no pino `STEP`. Quando a lei de controle fornece torque ($\tau$) ou aceleração angular ($\alpha = \tau / J$), a velocidade angular comandada resulta da integração temporal da aceleração, respeitando o torque máximo disponível e a curva de perda de passos (*pull-out torque*) especificada pelo fabricante.
2. **Saturação de Atuador e *Windup*:** tanto o torque quanto a frequência máxima de passos apresentam limites físicos finitos; em controladores com ação integral, a saturação do atuador exige medidas de proteção contra acúmulo excessivo do integrador (*anti-windup*).
3. **Resolução do Sensor e Amostragem:** a resolução discreta do encoder óptico `E38S6G5-600B-G24N` ([ficha técnica](../datasheets/Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf)) e o período de amostragem adotado influenciam diretamente a estimação de velocidade angular e a sensibilidade a ruídos de quantização.
4. **Segurança Física do Cabeamento:** o cabo do encoder acompanha o movimento do braço sem anel coletor elétrico (*slip ring*). Toda implementação embarcada deve incluir proteção de curso angular em software capaz de desabilitar o motor caso o braço exceda o limite mecânico seguro.

---

## Referências

* ALLEGRO MICROSYSTEMS. *A4988 — DMOS Microstepping Driver with Translator and Overcurrent Protection*. Disponível em: [`datasheets/Ficha Técnica - Driver Motor de Passo (A4988).pdf`](../datasheets/Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf).
* MASSACHUSETTS INSTITUTE OF TECHNOLOGY (MIT). Department of Mechanical Engineering. *2.004 Dynamics and Control II — Problem Set #10 (Solution): Inverted Pendulum*. Fall 2007. Disponível em: [`docs/artigo/pendulo_invertido_controle.pdf`](artigo/pendulo_invertido_controle.pdf).
* MINEBEA MOTOR MANUFACTURING CORPORATION. *17PM-K Series Hybrid Stepping Motor Datasheet*. Disponível em: [`datasheets/Ficha Técnica - Motor de Passo NEMA 14 (17PM-K).pdf`](../datasheets/Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf).
* PHOTOELECTRIC INCREMENTAL ROTARY ENCODER. *E38S6G5 Series Specification Sheet*. Disponível em: [`datasheets/Ficha Técnica - Encoder Óptico Incremental (E38S6G5-600B-G24N).pdf`](../datasheets/Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf).
