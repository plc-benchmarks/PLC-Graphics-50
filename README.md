# PLC50 replication materials

This package contains the benchmark inputs, reference annotations, original prompt templates, 1,350 retained LLM explanations, and the final assessment records.

## Contents

- `prompts/`: four original prompt templates.
- `benchmark/image/<pou_id>/`: network PNGs in numeric filename order, plus `variables.txt` containing the exact interface declarations.
- `benchmark/plcopen_xml/`: 50 individual PLCopen XML files.
- `benchmark/node_edge/`: 50 original textual Node-Edge inputs.
- `benchmark/reference_answers.json`: 50 bilingual reference explanations and 425 bilingual atomic semantic facts, together with POU language, difficulty, and control-task category. Only the evaluation-version wording is included.
- `responses/<model>/`: 450 original TXT explanations per model. Filenames follow `<pou_id>__<representation>__run<index>.txt`, with representation `image`, `xml`, or `nodeedge`, and index 1–3.
- `experiment_config.json`: archived model settings, prompt checksums, random seed, and original execution order. No API credentials are included.
- `PLC50_Assessment.xlsx`: final assessment workbook, including fact-level assessments, claim-level assessments, response-level H counts, and a data dictionary.

## Reconstructing inputs

Read the prompt templates using UTF-8-sig and strip outer whitespace. Replace `{program_input}` with the corresponding input. For XML and Node-Edge, read the input file using UTF-8-sig and universal newline handling. For Image, attach all PNGs in ascending numeric network order and substitute the following text using the corresponding POU ID, image count, and `variables.txt` text:

```text
POU: <pou_id>. The <number> attached images are successive numbered NETWORKS of this POU, in program execution order.

Variable declarations from the same POU (names, types and explicit initial values only; no logic from XML is supplied):
<interface_declarations>
```

Reference explanations and atomic facts are for evaluation only, not model input.

## Assessment data and statistical conventions

The assessment workbook contains 11,475 fact-level records (`Fact_Assessment`), 931 claim-level records (`Hallucination_Assessment`), and 1,350 response-level H summaries (`Hallucination_Response_Level`). Join records to the response files using `Source Model` and `Job ID`; add `BF ID` or `Claim ID` to identify individual assessment records. G1 and G2 are the initial assessment fields and final labels are used for the reported performance metrics. The response-level sheet is derived data, not an additional round of assessment.

C, E, M, and A are mutually exclusive fact-level labels. H is assessed separately: only `REFUTED` claim statuses contribute to the H count. Two `UNDETERMINED` final statuses are excluded from H. All 1,350 responses are included in the response-level assessment as confirmed by the author; the 1,014 responses with no claim-level records have zero recorded H counts. CR, ER, MR, AR, and NHR use the number of reference fact assessments as their denominator. H agreement uses the two initial response-level counts; binary agreement uses whether each count exceeds zero.

The final labels comprise C = 10,051, E = 147, M = 18, A = 1,259, and H = 104. For Table 9, fact-level agreement is 90.36% (Cohen's kappa = 0.663). H binary agreement is 85.78% (binary kappa = 0.522), exact count agreement is 80.44%, and mean absolute error is 0.425. The overall CR, ER, MR, AR, and NHR are 87.59%, 1.28%, 0.16%, 10.97%, and 0.91%, respectively.

## Archived execution settings and scope

The archived execution settings in `experiment_config.json` record DeepSeek model ID `deepseek-v4.1-flash` with high reasoning effort, medium reasoning effort for GPT-6 Astra and Gemini, and a 32,768-token output limit for all models. One Gemini job (`FBD_MED_012__nodeedge__run2`) recorded `gemini-3.8-flash-medium` rather than `gemini-3.8-flash`. The recorded API endpoints are third-party gateways. The original settings and all 1,350 answers are retained unchanged, including responses that do not follow the single-paragraph instruction.

The reference annotations retain the evaluation-version wording for `FBD_HARD_004-BF06` and `LD_HARD_016-BF09`; separate expert sign-off on these two wording clarifications is not documented in the supplied records. The package does not include statistical analysis scripts, a separate semantic failure category annotation dataset, or raw API envelopes. It supports recalculation from the released records but does not itself establish independent expert validation or exhaustive functional correctness.
