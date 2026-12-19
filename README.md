# PLC50 replication materials

This package contains the benchmark inputs, reference annotations, original prompt templates, 1,350 retained LLM explanations, and the final assessment records.

## Contents

- `prompts/`: four original prompt templates.
- `benchmark/image/<pou_id>/`: network PNGs in numeric filename order, plus `variables.txt` containing the exact interface declarations.
- `benchmark/plcopen_xml/`: 50 individual PLCopen XML files.
- `benchmark/node_edge/`: 50 original textual Node-Edge inputs.
- `benchmark/reference_answers.json`: 50 bilingual reference explanations and 425 bilingual atomic semantic facts, together with POU language, difficulty, and control-task category. Only the evaluation-version wording is included.
- `responses/<model>/`: 450 original TXT explanations per model. Filenames follow `<pou_id>__<representation>__run<index>.txt`, with representation `image`, `xml`, or `nodeedge`, and index 1–3.
- `PLC50_Assessment.xlsx`: final assessment workbook, including fact-level assessments, claim-level assessments, response-level H counts, and a data dictionary.
