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

## Worked system qualification and experimental decision (NOT_RUN)

Reconcile AGENTS, current architecture, existing ADRs, source lineage and university requirements. Do not equate WEDA-FALL or host replay with wearable performance. Candidate fixture: one synthetic critical event with stable UUID, edge reboot before send, duplicate QoS delivery, backend commit then lost application ACK. Observe edge pending state, server record and acknowledgement identity independently; PUBACK alone is not proof of persistence. Duplicate delivery must not yield another logical alert. Distinguish occurrence time and receipt time; reject unauthorized device/topic mismatch under approved contract. Compare current outbox/retry and minimal correction through state-machine/fault tests before changing architecture.

For detection, define dataset provenance, annotation, participant/session grouping, training/calibration/holdout split before tuning, baseline, false alarm and missed-event denominators, event detection latency and uncertainty. Include daily activity and difficult negatives; no participant leakage. Real wearable, battery, radio and caregiver workflow require separate authorized HIL/user evaluation; safety and ethics govern any human data. Use contract tests for deterministic state, scientific eval for detector, native Android/backend integration for transport and caregiver task review. Research current methods and hardware choices when material, without imposing model or threshold. Record revision, fixture/source hashes, timing trace, observed outcome and limits; no clinical claims. [NASA V&V](https://www.nasa.gov/reference/5-0-product-realization/), [scikit-learn leakage guidance](https://scikit-learn.org/stable/common_pitfalls.html).

### Auditoria de evidência e oráculos de entrega crítica (2026-12-15)

Baseline `b1678f7774f3ec05770374e8449a45aebece88a4` (532 blobs). Fontes lidas: [docs/quality/critical-delivery-validation.md](https://github.com/Soturine/tcc/blob/b1678f7774f3ec05770374e8449a45aebece88a4/docs/quality/critical-delivery-validation.md) e [backend/scripts/virtualDevice/criticalDeliveryScenarios.js](https://github.com/Soturine/tcc/blob/b1678f7774f3ec05770374e8449a45aebece88a4/backend/scripts/virtualDevice/criticalDeliveryScenarios.js). O documento relata resultados históricos de execução native/backend/MySQL e 20/20 cenários com dispositivo virtual; HIL permanece pendente. Não reclassificar evidência histórica como execução desta auditoria.

**Achado pedagógico já corrigido no projeto.** No cenário 7, a expectativa de que o commit ocorreria somente na segunda tentativa era mais rígida que a propriedade necessária: MySQL pausado pode concluir a primeira transação depois de retornar; uma repetição posterior pode ser duplicate. O oráculo correto verifica ausência de ACK antes de commit. Preservar essa correção e usá-la como exemplo de teste do contrato causal, não da trajetória incidental. Não reintroduzir o teste rígido em uma refatoração.

O script existente usa backend real, proxy TCP/DB e dispositivo emulado, identidade UUID e verificações de ACK/payload. Isso é uma integração relevante, não execução do firmware real. A proposta anterior precisa reaproveitar essa camada e só acrescentar evidência realmente faltante.

| Camada | Evidência e limite |
|---|---|
| Detecção | Dataset/replay com separação por indivíduo/sessão, matriz de confusão, latência, falsos positivos/negativos. Não inferir precisão clínica de testes do transporte. |
| Firmware/transporte | Propriedade commit antes de ACK, idempotência e restauração após interrupção; admitir tentativas válidas alternativas. |
| Backend e banco | Falhas controladas, reconciliação e identidade estável; verificar estado durável, não apenas resposta HTTP/MQTT. |
| App e offline | Jornada autorizada de alerta, sincronização e erro visível; avaliar acessibilidade e casos offline. |
| HIL | Replay/medição com hardware e condições explicitados, segurança e consentimento; não confundir com virtual device. |

**Plano:** inventariar cenários existentes e suas garantias; escolher falhas ainda não cobertas mediante evidência; teste de integração com ambiente isolado e relógio/causalidade confiáveis; propriedades e model-based se simplificarem combinações; medir latência e FP/FN apenas por execução real. Comparar mudanças por adequação ao risco, preservando baseline acadêmica, rastreabilidade e arquitetura que já atende. Pesquisar documentação ESP-IDF/MQTT, Android e técnicas de avaliação atuais conforme escolha. Referências iniciais: [OASIS MQTT v5](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html), [ESP-IDF](https://docs.espressif.com/projects/esp-idf/), [Android testing](https://developer.android.com/training/testing). Não coletar dados sensíveis, gerar falsas alegações de segurança ou certificação, nem executar hardware/serviço nesta revisão. NOT_RUN.
