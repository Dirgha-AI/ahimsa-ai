<p align="center">
  <img src="assets/banner.png" alt="Ahimsa AI separate harm and benefit scores with hard governance boundaries" width="100%">
</p>

<h1 align="center">Ahimsa AI</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://github.com/Dirgha-AI/ahimsa-ai/actions/workflows/ci.yml"><img src="https://github.com/Dirgha-AI/ahimsa-ai/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<p align="center"><strong>An impact assessment that scores harm and benefit separately, refuses five red lines, and compiles its verdict into rules a runtime gate can enforce.</strong></p>

Dirgha is security, control and payment infrastructure for enterprise agents and robots. Ahimsa AI is the assessment that runs before a deployment exists and hands its result to Dirgha Guard. It is a standards and research repository, not a product surface.

*Ahimsa* means non-harm.

## What it is

Most algorithmic impact assessments score risk on one axis and end in a PDF that nothing enforces. Ahimsa AI (the Ahimsa Impact Assessment, AIA v1.1) scores two things that cannot be traded against each other, and turns an approved assessment into a signed boundary manifest that the gate checks on every agent tool call.

## What it does

1. **Scores risk of harm, from 0 to 187.5.** Severity times likelihood times population affected, with a multiplier for the whole deployment: data sources, worker protections, hardware reuse and how autonomous it is. The energy calibration does not penalise a country for its grid's carbon mix.
2. **Scores public benefit, from 0 to 100.** Four 25-point parts: dignity for the people doing the work, fair return on data, public-good value, and a way for affected people to reach a human who can fix a decision.
3. **Refuses five red lines, whatever the scores.** Autonomous weapons, warrantless mass biometric surveillance, ranking people by demographic or hereditary traits, coercive transfers, and taking a community's data without consent.
4. **Compiles the verdict.** An approved or conditional project becomes a signed manifest for Dirgha Guard, so the assessment stops being a document and becomes a rule.

A high benefit score cannot buy back a high risk score, and the schema is built so it never can.

## How it works

```text
project description ──▶ harm axis ──┐
                                     ├──▶ red-line check ──▶ verdict
                     ▶ benefit axis ─┘          │ refuse
                                                ▼
                                     manifest (RFC 8785) ──▶ Dirgha Guard
```

The manifest is canonical JSON, signed, and contains the rules the gate enforces at runtime. A project that fails a red line gets no manifest at all.

## Try it

Python 3.10 or later, no dependencies.

```bash
git clone https://github.com/Dirgha-AI/ahimsa-ai.git
cd ahimsa-ai

python validate_schema.py                     # schema check on 50 systems and both examples
python tests/test_scorer.py                   # scorer unit tests
python benchmark/run_benchmark.py             # 50 systems, 1,000-trial sensitivity check
python benchmark/run_historical_disasters.py  # both stages on 20 documented failures
python scorer/scorer.py --config scorer/example_project.json --compile-manifest manifest.json
```

## Status and scope

- **Version 0.1.1 of the package, implementing version 1.1 of the assessment.**
- **Independent review is planned.** The weighting and red lines are published for public review.
- **The scores are a judgement with a formula attached.** The weights are this project's opinion, published so they can be argued with in public.
- **Benchmarks measure internal consistency.** The 50-system and 20-disaster sets test the scorer against examples this project chose; external validation is planned.
- **A manifest binds a runtime gate; it does not audit the project.** Everything the assessment does not ask about is not covered by the resulting rules.
- **Assessment scope.** Nothing here produces a regulatory finding; certification is not claimed.

## Repository layout

- `scorer/`: AIA v1.1 scorer and JSON schema
- `benchmark/`: the 50-system set, the sensitivity check and the historical-disaster set
- `examples/`: two worked projects, one approved and one refused
- `schema/`: the assessment schema and the manifest schema

## Related

- **Dirgha Guard** ([`lokahi`](https://github.com/Dirgha-AI/lokahi)) enforces the manifest at runtime.
- **Synthetic Humanism** ([`synthetic-humanism`](https://github.com/Dirgha-AI/synthetic-humanism)) holds the framework this assessment implements.
- **Dirgha:** [github.com/Dirgha-AI/dirgha](https://github.com/Dirgha-AI/dirgha)

MIT.
