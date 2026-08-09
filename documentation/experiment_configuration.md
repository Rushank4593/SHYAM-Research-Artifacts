# Final Experiment Configuration

## Pipeline

The final experiment was executed on all evidence-qualified campaigns with LLM-assisted semantic fallback enabled.

Command:

    python -m run_pipeline --enable-llm

No `--max-llm-commands` limit was specified. Therefore, all command occurrences unresolved after deterministic mapping were eligible for semantic analysis.

## Qualification

- Grouped observations: 2,509
- Qualified campaigns: 1,661
- Low-information observations: 848
- Qualification rate: 66.20%

## Command Mapping

- Total command occurrences: 2,189
- Rule-matched commands: 1,783
- Rule-unresolved commands: 406
- Deterministic coverage: 81.45%

## Semantic Mapping

- Commands received: 406
- Commands processed: 406
- Commands skipped: 0
- Accepted predictions: 203
- Unresolved after validation: 203
- Semantic recovery rate: 50.00%

## Hybrid Coverage

Mapped command occurrences:

    1,783 + 203 = 1,986

Overall command coverage:

    1,986 / 2,189 = 90.73%

## Campaign-Level Mapping

- Rule-only campaigns: 1,572
- LLM-assisted campaigns: 89
- Unmapped qualified campaigns: 0

## Multi-Provider Execution

Supported providers:

- Gemini
- Groq
- Mistral

The providers operate as alternative inference backends rather than as a voting ensemble.

Final experiment:

- Provider failovers: 51
- Final Groq responses: 151
- Final Mistral responses: 255

## Threat Severity

- Low: 1,457
- Medium: 93
- High: 84
- Critical: 27
- Average threat score: 12.88

## Interpretation

The 203 unresolved semantic predictions should not be interpreted as commands that were not evaluated. All 406 rule-unresolved commands were processed. A mapping was retained only when it satisfied the framework's confidence and evidence-validation criteria.

Similarly, the 848 low-information observations were separated before ATT&CK inference and should not be interpreted as mapping failures.
