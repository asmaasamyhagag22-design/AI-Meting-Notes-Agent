# AI Meeting Notes Agent — Synthetic Transcript Dataset

This dataset contains 30 short, realistic meeting transcripts for building and testing an AI Meeting Notes Agent.

## Structure

- `data/raw_transcripts/`
  - 30 `.txt` meeting transcript files.
- `data/expected_outputs/`
  - 30 expected JSON output files.
- `dataset_index.json`
  - Index of all examples, meeting types, line counts, and expected output paths.

## Meeting Categories

Each category has 5 examples:

1. Project update
2. Team planning
3. Sales call
4. Interview
5. Customer support call
6. General business meeting

## Expected Output Fields

Each expected JSON file contains:

- `file_name`
- `meeting_type`
- `expected_summary`
- `expected_decisions`
- `expected_action_items`
- `expected_risks`

## Notes

- The data is synthetic and does not include private or sensitive information.
- Some transcripts intentionally include ambiguous deadlines, missing owners, risks, or blockers.
- Use this dataset for prompt chaining, structured output extraction, evaluation, and testing.
