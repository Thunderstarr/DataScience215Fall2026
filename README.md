# DataScience215Fall2026

This is what I will use to store my Data-Science 215 projects.

## What did GD GPT learn from Geometry Dash levels?

**[Try the blind comparison and read the story](https://thunderstarr.github.io/DataScience215Fall2026/gd-gpt.html)** · [Open in Colab](https://colab.research.google.com/github/Thunderstarr/DataScience215Fall2026/blob/main/GD_GPT_Three_Questions.ipynb) · [Notebook](GD_GPT_Three_Questions.ipynb) · [Analysis data](GD_GPT_data.zip) · [Editable slides](GD_GPT_Six_Minute_Talk.pptx)

Can a model predict what a player would build next? I compared GD GPT with a simple rule that expects the next section to contain the same proportions of object types as the prompt.

- **Dataset.** After cleaning 12,118 files, I had 12,095 levels. A custom tokenizer cut the sequence length by 35.7%, saving 5.19 billion token positions.
- **Training.** Across 44 late evaluations, validation loss did not consistently improve. Training and generation results come from earlier runs on a broader collection.
- **Generation.** With 170 filtered examples, GD GPT led 53.1% to 51.4% on object-type overlap. When each of the 15 levels received equal weight, the simple rule won 48.4% to 44.8%. One level supplied 37 examples. The score ignores positions, order and playability.

### Reproduce the analysis

Open the notebook in Colab and choose **Runtime → Run all**. The notebook downloads the public ZIP. You can also place the ZIP next to the notebook. A CPU runtime is enough to analyze the saved runs.

| Inside GD_GPT_data.zip | What it contains |
| --- | --- |
| files.csv, archive.json | One anonymous row per input file, cleaning decisions and archive sizes |
| symbol_frequencies.csv, token_frequencies.csv | Counts before and after cleaning |
| loss.csv | 44 checkpoint evaluations across three late stages |
| holdout.csv | Split labels and content overlap flags for the evaluation audit |
| pairs.jsonl | 174 saved prompt, creator and model comparisons, including object coordinates |

The public data starts after parsing the original 1.54 GB ZIP. I left out the full player creations, creator names and original filenames. To repeat the raw scan with your own archive, use the optional Drive path in the notebook. The article also shows historical training data for context, separate from the current ZIP.

### Sources and tools

Louis Stark, CS/MATH 215, Fall 2026. Data from my GD AI project, including Geometry Dash editor records, tokenizer reports, training logs and saved generations. The notebook documents the analysis and links to [Bray–Curtis similarity](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.braycurtis.html), pandas and Numba. ChatGPT/Codex assisted with code, testing, visualizations, writing, the interactive page and presentation.
