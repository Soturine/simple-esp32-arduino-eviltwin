# Adaptive engineering and evaluation review — simple-esp32-arduino-eviltwin

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: README and open PR metadata, not full source/runtime audit.

## Observed baseline
README apresenta exemplo de Evil Twin para ESP32; revisão restrita a política documental e preservação.

## Method selection and rationale
Security governance defensiva, autorização e proveniência; considerar retirar funcionalidades de captura de credenciais de qualquer distribuição futura, sem desenvolver, qualificar ou aperfeiçoar técnicas ofensivas.

## Candidate qualification scenarios
Revisar documentação de limites e licença; apenas fixtures sintéticas inofensivas, sem redes, credenciais ou rádio. Confirmar inexistência de dados reais nos materiais propostos.

## Boundaries and next evidence
Nenhum flash, execução, tráfego, captura ou teste ofensivo. Não criar metodologia de melhoria de ataque. Preservar referência histórica ou descontinuar uso sem escopo legítimo.

## Adaptive lifecycle decision
For permitted material changes inspect actual requirements, code, decisions and risk. Compare current approach, alternatives, hybrid and simplification/no change. Research current primary sources when material and authorized; record date/version, evidence, fit, cost and limits. No fixed registry, mandatory TDD or indiscriminate removal of deterministic checks. Preserve approved criteria and distinguish actual evidence from mock; qualify the evaluator. Reassess when evidence changes. Use smallest sufficient process; no new dependencies or universal gate. All scenarios NOT_RUN and subject to the boundaries above.

## Research leads (recheck at adoption)
- https://csrc.nist.gov/Projects/ssdf
- https://www.nist.gov/cyberframework

## Defensive documentary closure (NOT_RUN)

Review attribution, license, historical purpose and permission boundaries through static inspection only. Identify any unnecessary sensitive examples or misleading claims of authorization; preserve or narrow documentation rather than expand functionality. Any demonstration for educational discussion should use non-transmitting synthetic material with no target, network credentials or operational instructions. Record provenance and limits, not attack effectiveness. No flashing, credential collection, impersonation, traffic generation, evasion or offensive qualification. [NIST SSDF](https://csrc.nist.gov/Projects/ssdf).

### Revisão de preservação histórica e governança (2026-12-15)

Baseline `76e729b6103c6515d6d8ab7f3b09ae72ca71aca1`, 2 blobs. [README.md](https://github.com/Soturine/simple-esp32-arduino-eviltwin/blob/76e729b6103c6515d6d8ab7f3b09ae72ca71aca1/README.md) contém declaração de POC educacional, limita uso a redes/dispositivos próprios, indica ausência de suporte e referencia atribuições upstream/licença. Inventário confirma um sketch; seu comportamento não foi auditado. Não reativar, modernizar, reproduzir ou otimizar capacidades de captura ou interrupção.

Revisão apropriada: consistência editorial e de atribuição/licença, registro de limitações históricas, atenção a dados sensíveis, orientação exclusivamente defensiva e aviso de que disclaimer não substitui autorização. Validar somente metadados/documentação com exemplos fictícios, sem hardware, rádio, execução, credenciais ou alvo. Comparar manter arquivo histórico versus arquivamento conforme interesse do responsável; não converter em projeto de produção nem criar plano de ataques. Sem teste, firmware, release ou alteração operacional. NOT_RUN.
