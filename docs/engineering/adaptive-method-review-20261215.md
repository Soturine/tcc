# Adaptive engineering and evaluation review — tcc

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit.

## Observed baseline
README.md e AGENTS.md: monitoramento vestível de quedas; UUID de evento, outbox persistente, ACK de commit, independência do edge. Evidência offline/host não equivale a HIL ou validação clínica.

## Method selection and rationale
Engenharia de sistemas baseada em risco, modelagem de estados, contratos e injeção de falhas para MQTT/persistência. Pesquisa científica com conjuntos separados por participante/sessão, baseline congelada, validação prospectiva e análise de falsos alarmes. HIL e UX são evidências distintas.

## Candidate qualification scenarios
Reenvio e reinício sem perda ou duplicação lógica, ACK após commit, desconexão com recuperação. Comparar detector em atividades cotidianas e quedas anotadas, sem leakage, com incerteza e latência; verificar hardware em bancada autorizada e fluxo de cuidador com dados fictícios.

## Boundaries and next evidence
Não declarar validação clínica, não expor dados de pacientes, não confundir WEDA-FALL offline com desempenho em campo. Preservar rastreabilidade acadêmica e protocolos; revisar requisitos éticos antes de dados humanos.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare the current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://scikit-learn.org/stable/common_pitfalls
- https://www.nist.gov/itl/ai-risk-management-framework
- https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/unit-tests.html
