# Fichas Técnicas dos Componentes da Bancada

Este diretório reúne as folhas de dados (*datasheets*) oficiais dos componentes eletromecânicos e eletrônicos que compõem a bancada experimental do pêndulo invertido rotativo. A Tabela 1 relaciona cada componente à sua função no sistema e ao respectivo documento técnico.

**Tabela 1** — Índice de fichas técnicas dos componentes da bancada experimental

| Componente | Modelo | Função na Bancada | Ficha Técnica |
| :--- | :--- | :--- | :--- |
| **Motor de Passo Bipolar (NEMA 14)** | Minebea `17PM-K` (`17PM-K044U`) | Atuador rotativo acoplado ao braço horizontal do pêndulo | [`Ficha Técnica - Motor de Passo NEMA 14 (17PM-K).pdf`](Ficha%20T%C3%A9cnica%20-%20Motor%20de%20Passo%20NEMA%2014%20%2817PM-K%29.pdf) |
| **Driver de Motor de Passo** | Allegro `A4988` | Acionamento das bobinas em micropasso (`STEP`/`DIR`/`ENABLE`, configurado para $1/16$ de passo = $3200\text{ passos/volta}$) | [`Ficha Técnica - Driver Motor de Passo (A4988).pdf`](Ficha%20T%C3%A9cnica%20-%20Driver%20Motor%20de%20Passo%20%28A4988%29.pdf) |
| **Encoder Óptico Incremental** | Série `E38S6G5-600B-G24N` ($600\text{ PPR}$) | Medição do ângulo da haste ($\theta$) em quadratura $4\times$ ($2400\text{ CPR}$, resolução de $0,15^\circ/\text{pulso}$) | [`Ficha Técnica - Encoder Óptico Incremental (E38S6G5-600B-G24N).pdf`](Ficha%20T%C3%A9cnica%20-%20Encoder%20%C3%93ptico%20Incremental%20%28E38S6G5-600B-G24N%29.pdf) |

*Fonte: Compilado pelos autores a partir da documentação oficial dos respectivos fabricantes.*

---

## Notas Técnicas de Integração Elétrica

* **Encoder (`E38S6G5-600B-G24N`):** possui saída do tipo coletor aberto (*open-collector* NPN) nos canais **A** e **B**, exigindo resistores de *pull-up* referenciados a **$3,3\text{ V}$** para interface segura com os pinos GPIO do **ESP32** (consulte a ficha técnica na Tabela 1 para o esquema de cores e alimentação).
* **Driver `A4988`:** a corrente limite ($V_{\text{ref}}$) deve ser ajustada no potenciômetro da placa antes da energização do motor de passo, prevenindo sobreaquecimento do driver ou das bobinas do NEMA 14. O motor jamais deve ser desconectado enquanto a fonte de potência estiver energizada.
* **Microstepping ($1/16$):** os pinos `MS1`, `MS2` e `MS3` da shield devem permanecer em nível lógico alto (`HIGH`) para operação em $1/16$ de passo ($3200\text{ passos/volta}$), atenuando vibrações e ressonâncias mecânicas transmitidas à haste.
