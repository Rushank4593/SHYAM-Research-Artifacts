# SHYAM Research Artifacts

This repository contains the experimental artifacts and reproducibility materials associated with the SHYAM honeypot threat-intelligence framework.

SHYAM analyzes heterogeneous honeypot telemetry through evidence-based campaign qualification, hybrid MITRE ATT&CK mapping, selective LLM-assisted semantic analysis, threat scoring, and structured intelligence generation.

## Repository Contents

### experimental_results/

Contains the final aggregate experimental outputs.

- `summary.json`  
  Aggregate statistics from the final experiment, including campaign qualification, command mapping, LLM-assisted recovery, provider failover information, ATT&CK technique distribution, and threat severity results.

- `campaign_summary.csv`  
  Compact campaign-level results intended for statistical analysis and comparison.

### representative_campaigns/

Contains sanitized representative campaign-intelligence examples used to illustrate the final structured intelligence output of SHYAM.

### documentation/

Contains supporting information describing the final experiment configuration and interpretation of the published artifacts.

## Final Experimental Results

The final evaluation produced:

- Grouped observations: 2,509
- Qualified campaigns: 1,661
- Low-information observations: 848
- Qualification rate: 66.20%

### Command Mapping

- Total command occurrences: 2,189
- Deterministically mapped commands: 1,783
- Deterministic command coverage: 81.45%
- Rule-unresolved commands: 406
- Commands processed by semantic analysis: 406
- Accepted LLM-assisted mappings: 203
- Remaining unresolved commands: 203
- Hybrid command coverage: 90.73%

### Campaign Mapping

- Rule-only campaigns: 1,572
- LLM-assisted campaigns: 89
- Completely unmapped qualified campaigns: 0

### Threat Prioritization

- Average threat score: 12.88
- Low severity campaigns: 1,457
- Medium severity campaigns: 93
- High severity campaigns: 84
- Critical severity campaigns: 27

## Multi-Provider Semantic Inference

The semantic mapping layer supports Gemini, Groq, and Mistral as alternative inference providers.

The providers are not used as a voting ensemble. Instead, the scheduler can redirect a request to another provider when recoverable failures such as rate limiting or temporary service errors occur.

In the final experiment:

- Semantic commands processed: 406
- Provider failovers: 51
- Commands skipped: 0

## Reproducibility Note

The files in this repository correspond to the final uncapped experiment in which every command occurrence unresolved by deterministic mapping was eligible for semantic analysis.

The public artifact repository contains only the materials intended for research reproducibility. Internal development files, caches, credentials, and private project history are not included.

## Project Status

These artifacts accompany the journal evaluation of the SHYAM framework.
