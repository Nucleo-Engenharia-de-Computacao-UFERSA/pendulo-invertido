# Bancada Experimental de Pêndulo Invertido Rotativo

## Abstract

This repository provides the shared technical documentation and theoretical baseline for an academic **Rotary Inverted Pendulum (Furuta Pendulum)** experimental testbed developed at the **Universidade Federal Rural do Semi-Árido (UFERSA — Pau dos Ferros Campus)** for the *Control Systems II* course in Computer Engineering. The physical apparatus integrates a bipolar **NEMA 14 stepper motor** (`17PM-K`), an **`A4988`** microstepping driver, an incremental optical rotary encoder (`E38S6G5-600B-G24N`, $600\text{ PPR}$), and an **ESP32** microcontroller.

Designed as a common reference to be linked by individual student repositories, this repository intentionally omits ready-made embedded firmware and telemetry dashboards. Instead, it consolidates the symbolic mathematical modeling ([`docs/fundamentacao_teorica.md`](docs/fundamentacao_teorica.md)), the reference analytical modeling document ([`docs/artigo/pendulo_invertido_controle.pdf`](docs/artigo/pendulo_invertido_controle.pdf)), official component datasheets ([`datasheets/`](datasheets/README.md)), standardized hardware pinout, operational safety constraints, and photographic documentation of the testbed.

---

## 1. Apresentação e Propósito Didático

A bancada experimental do **Pêndulo Invertido Rotativo (Pêndulo de Furuta)** constitui uma plataforma didática compartilhada para o estudo prático de modelagem dinâmica e controle de sistemas instáveis em malha aberta. O sistema físico integra um motor de passo bipolar **NEMA 14 (`17PM-K`)**, um driver de micropasso **`A4988`**, um encoder óptico incremental de **$600\text{ PPR}$ (`E38S6G5-600B-G24N`)** e um microcontrolador **ESP32**.

O presente repositório foi estruturado como base documental comum para ser referenciada nos repositórios individuais dos estudantes e utilizada por turmas futuras. Por diretriz pedagógica, **elementos autorais de firmware embarcado e dashboards de telemetria não integram este acervo**, garantindo que cada aluno ou equipe realize o levantamento experimental dos parâmetros, conceba sua própria estratégia de controle e desenvolva sua implementação em repositório independente (Seção 7).

---

## 2. Contexto Acadêmico

As informações institucionais vinculadas à bancada e à disciplina encontram-se sumarizadas na Tabela 1.

**Tabela 1** — Dados institucionais e enquadramento acadêmico do projeto

| Campo | Informação |
| :--- | :--- |
| **Instituição** | Universidade Federal Rural do Semi-Árido (UFERSA) — Campus Pau dos Ferros |
| **Curso** | Engenharia de Computação |
| **Disciplina** | Sistemas de Controle II |
| **Orientador** | Prof. Cecilio Martins de Sousa Neto |

*Fonte: Elaborado pelos autores.*

---

## 3. Bancada Experimental

A configuração física da planta é ilustrada nas Figuras 1 a 5. As Figuras 1, 2 e 3 registram, respectivamente, a haste estabilizada na vertical superior ($180^\circ$), a vista geral da bancada e a eletrônica baseada em ESP32 com shield `A4988`. A Figura 4 apresenta o detalhamento construtivo dos componentes eletromecânicos e a Figura 5 exibe uma demonstração dinâmica do sistema em operação.

**Figura 1** — Pêndulo equilibrado no topo ($180^\circ$), **Figura 2** — Bancada experimental completa e **Figura 3** — Eletrônica de controle (ESP32 e shield `A4988`)

| Figura 1 — Pêndulo equilibrado ($180^\circ$) | Figura 2 — Bancada experimental | Figura 3 — Eletrônica (ESP32 + `A4988`) |
| :---: | :---: | :---: |
| ![Pêndulo equilibrado no topo](assets/img/pendulo_equilibrado.jpeg) | ![Bancada experimental completa](assets/img/bancada.jpeg) | ![Eletrônica ESP32 e Shield A4988](assets/img/esp32_shield.jpeg) |

*Fonte: Acervo fotográfico original produzido no repositório [AndersonCSM/control_systems](https://github.com/AndersonCSM/control_systems).*

**Figura 4** — Detalhamento construtivo da montagem, do motor de passo, do encoder óptico e do driver `A4988`

![Detalhamento construtivo dos componentes da bancada](assets/img/galeria_prototipo.jpg)

*Fonte: Elaborado por Stheffany da Câmara Guilhermino no repositório [cstherg/pendulo-invertido-esp32](https://github.com/cstherg/pendulo-invertido-esp32).*

**Figura 5** — Demonstração dinâmica da bancada experimental em funcionamento

<p align="center">
  <img src="assets/pendulo_funcionamento.gif" alt="Demonstração dinâmica da bancada experimental em funcionamento" width="300">
</p>

*Fonte: Acervo audiovisual original da bancada experimental ([AndersonCSM/control_systems](https://github.com/AndersonCSM/control_systems)).*

---

## 4. Estrutura do Repositório e Materiais de Estudo

A organização dos arquivos e diretórios deste repositório encontra-se esquematizada abaixo:

```text
pendulo-invertido-base/
├── README.md                                                                # Documentação geral, hardware, restrições e índice de equipes
├── assets/
│   ├── pendulo_funcionamento.gif                                            # Registro animado da bancada em operação (8s–24s)
│   └── img/                                                                 # Registros fotográficos da bancada física
│       ├── pendulo_equilibrado.jpeg                                         # Haste em equilíbrio vertical superior (180°)
│       ├── bancada.jpeg                                                     # Vista geral da estrutura mecânica da bancada
│       ├── esp32_shield.jpeg                                                # Eletrônica de controle (ESP32 + Shield A4988)
│       └── galeria_prototipo.jpg                                            # Detalhamento construtivo (montagem, motor, encoder e driver)
├── datasheets/                                                              # Fichas técnicas oficiais dos componentes
│   ├── README.md                                                            # Índice técnico e notas de integração elétrica
│   ├── Ficha Técnica - Motor de Passo NEMA 14 (17PM-K).pdf                  # Motor de passo bipolar NEMA 14 Minebea 17PM-K
│   ├── Ficha Técnica - Driver Motor de Passo (A4988).pdf                    # Driver de micropasso Allegro A4988
│   └── Ficha Técnica - Encoder Óptico Incremental (E38S6G5-600B-G24N).pdf   # Encoder óptico incremental 600 PPR
└── docs/
    ├── fundamentacao_teorica.md                                             # Modelagem física simbólica, linearização e considerações práticas
    └── artigo/
        └── pendulo_invertido_controle.pdf                                   # Referência analítica de modelagem (MIT 2.004, Fall 2007)
```

Os conteúdos técnicos disponibilizados para consulta encontram-se divididos em três eixos:

1. **Fundamentação Teórica ([`docs/fundamentacao_teorica.md`](docs/fundamentacao_teorica.md)):** apresenta os parâmetros físicos a serem medidos em laboratório ($m$ e $l$), a modelagem simbólica pela Segunda Lei de Newton, a linearização em torno do equilíbrio superior ($180^\circ$), a análise de estabilidade em malha aberta e os aspectos práticos de atuação na bancada.
2. **Referência Analítica de Modelagem ([`docs/artigo/pendulo_invertido_controle.pdf`](docs/artigo/pendulo_invertido_controle.pdf)):** material de apoio do *Massachusetts Institute of Technology* (*2.004 Dynamics and Control II — Problem Set #10*, 2007) contendo o equacionamento clássico do pêndulo invertido e a discussão de estabilidade em malha aberta e fechada.
3. **Fichas Técnicas dos Componentes ([`datasheets/README.md`](datasheets/README.md)):** documentação oficial dos fabricantes do motor de passo [`17PM-K`](datasheets/Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf), do driver [`A4988`](datasheets/Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf) e do encoder óptico [`E38S6G5-600B-G24N`](datasheets/Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf).

---

## 5. Hardware e Pinagem Padrão da Bancada

Para preservar a compatibilidade entre diferentes implementações sem alteração da fiação física da shield, a bancada adota o mapeamento de pinos no **ESP32 DevKit (30 pinos)** especificado na Tabela 2. Os limites elétricos, o esquema de cores da fiação e os parâmetros nominais devem ser verificados diretamente nas fichas técnicas correspondentes.

**Tabela 2** — Mapeamento padrão de hardware e pinagem da bancada experimental (ESP32 DevKit 30 pinos)

| Componente | Especificação | Pino ESP32 | Observação | Ficha Técnica |
| :--- | :--- | :---: | :--- | :--- |
| **Encoder Incremental (Canal A)** | `E38S6G5-600B-G24N` ($600\text{ PPR} \implies 2400\text{ CPR}$ em $4\times$) | `GPIO 32` | Saída *open-collector*, *pull-up* para $3,3\text{ V}$ | [Encoder](datasheets/Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf) |
| **Encoder Incremental (Canal B)** | Resolução angular de $0,15^\circ/\text{pulso}$ | `GPIO 33` | Saída *open-collector*, *pull-up* para $3,3\text{ V}$ | [Encoder](datasheets/Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf) |
| **Driver Motor de Passo (`STEP`)** | `A4988` em $1/16$ microstepping ($3200\text{ passos/volta}$) | `GPIO 25` | Trem de pulsos de velocidade angular | [Driver `A4988`](datasheets/Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf) |
| **Driver Motor de Passo (`DIR`)** | Motor bipolar NEMA 14 (`17PM-K044U`) | `GPIO 26` | Seleção do sentido de rotação | [Motor NEMA 14](datasheets/Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf) |
| **Driver Motor de Passo (`ENABLE`)** | Habilitação das bobinas do motor | `GPIO 27` | Ativo em nível lógico baixo (`LOW`) | [Driver `A4988`](datasheets/Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf) |

*Fonte: Elaborado pelos autores com base no circuito da bancada e nas fichas técnicas dos componentes em [`datasheets/`](datasheets/README.md).*

---

## 6. Pontos de Atenção e Restrições Físicas da Bancada

Antes da energização ou da execução de ensaios experimentais na bancada, devem ser observadas rigorosamente as seguintes restrições físicas e de segurança:

1. **Limitação Física do Cabeamento (Ausência de *Slip Ring*):** toda implementação embarcada deve monitorar o deslocamento angular do braço e **desabilitar imediatamente o driver (`ENABLE = HIGH`)** caso a excursão ultrapasse o limite mecânico seguro (recomenda-se em torno de $\pm 130^\circ$), prevenindo torção e rompimento do chicote do encoder.
2. **Saturação de Torque e Perda de Passos (*Pull-out Torque*):** motores de passo perdem sincronismo quando submetidos a variações bruscas de frequência ou velocidades superiores à curva de torque do modelo `17PM-K`, conforme especificado em [`Ficha Técnica - Motor de Passo NEMA 14 (17PM-K).pdf`](datasheets/Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf).

---

## 7. Membros e Repositórios de Implementação

A Tabela 3 lista os discentes envolvidos nos trabalhos com a bancada experimental, enquanto a Tabela 4 centraliza os repositórios independentes que contêm o firmware, os experimentos e eventuais interfaces desenvolvidas por cada equipe.

**Tabela 3** — Membros vinculados aos trabalhos com a bancada experimental

| Membro | GitHub |
| :--- | :--- |
| **Anderson Carlos da Silva Morais** | [@AndersonCSM](https://github.com/AndersonCSM) |
| **Enthony Araujo de Oliveira** | [@enthonyaraujo](https://github.com/enthonyaraujo) |
| **Ana Jackeline Alves da Silva** | — |
| **Wiliane da Silva Lima** | — |
| **Miqueias Nilton de Araujo** | — |
| **Stheffany da Câmara Guilhermino** | [@cstherg](https://github.com/cstherg) |
| **João Lucas Oliveira de Andrade** | [@Iucasoa](https://github.com/Iucasoa) |

*Fonte: Elaborado pelos autores.*

**Tabela 4** — Repositórios individuais e em equipe com implementações próprias na bancada

| Equipe / Membros | Estratégia de Controle | Repositório Próprio |
| :--- | :--- | :--- |
| **Anderson Carlos da Silva Morais** e **Enthony Araujo de Oliveira** | PID via Lugar Geométrico das Raízes (LGR) + ESP32 + Dashboard | [AndersonCSM/control_systems](https://github.com/AndersonCSM/control_systems) · [enthonyaraujo/control-systems](https://github.com/enthonyaraujo/control-systems) |
| **Stheffany da Câmara Guilhermino** | PID via Lugar Geométrico das Raízes (LGR) + ESP32 | [cstherg/pendulo-invertido-esp32](https://github.com/cstherg/pendulo-invertido-esp32) |

*Fonte: Elaborado pelos autores.*

---

## 8. Como Referenciar este Repositório

Nos repositórios individuais desenvolvidos para a bancada, recomenda-se referenciar esta documentação base e manter os créditos das figuras originais conforme o modelo abaixo:

```markdown
> Este projeto implementa uma solução própria de controle para a bancada experimental documentada no repositório base **[pendulo-invertido-base](URL_DESTE_REPOSITORIO)**.
> Os registros fotográficos originais da bancada física são de autoria dos repositórios [AndersonCSM/control_systems](https://github.com/AndersonCSM/control_systems) e [cstherg/pendulo-invertido-esp32](https://github.com/cstherg/pendulo-invertido-esp32).
```
