[![zh-TW](https://img.shields.io/badge/lang-zh--TW-red)](README.md) [![English](https://img.shields.io/badge/lang-English-blue)](README.en.md)

# Datasheet Electronic Component Specification Extractor

This project uses a local Python pipeline with Azure OpenAI to automatically extract electronic component specifications from datasheet PDFs, and outputs them in a fixed JSON / CSV format along with an accuracy report.

Goals:

1. Apply a VLM to dimension drawings.
2. Make the model output JSON reliably, instead of relying on prompting alone.
3. Batch-process 10 datasheets and calculate accuracy.
4. Build a local WebApp so users can upload files and try it out.

---

The project uses a hybrid extraction pipeline:

- PDF text and table fields: a local PDF parser extracts the text first, then Azure OpenAI performs structured extraction.
- Dimension drawing fields: datasheet pages are converted to images, and an Azure VLM reads the package outline / mechanical dimensions.
- JSON format stability: Pydantic schema + Azure Responses API structured output.
- Post-processing and validation: a Python validator fixes common formatting issues and evidence inconsistencies.
- Evaluation: results are compared with the answer key in `specbook.xlsx` to calculate accuracy.
- WebApp: a local demo interface built with Streamlit.

---

## Project Structure

```text
datasheet_hw/
├── app.py                 # Streamlit WebApp
├── main_full.py            # Full batch pipeline: VLM dimensions + text electrical extraction
├── azure_backend.py        # Azure OpenAI / Responses API calls
├── pdf_reader.py           # PDF text extraction and page-to-image conversion
├── schema.py               # Pydantic structured output schema
├── validators.py           # Local post-processing and sanity checks
├── evaluator_full.py       # Full 100-cell accuracy evaluation
├── data/
│   ├── *.pdf               # Datasheet PDFs
│   └── specbook.xlsx       # Answer key
└── output/
    ├── full_results.json   # Full extraction results
    ├── usage_log.jsonl     # Azure token usage log
    └── pages/              # PDF page screenshots
```

## Fields

The project extracts 10 fields:

- Part Number
- Minimum Operating Temperature(°C)
- Maximum Operating Temperature (°C)
- Maximum Length (mm)
- Maximum Width (mm)
- Maximum Height (mm)
- PIN Number
- I_O, I_F (A)
- V_F(Forward Voltage) (V)
- V_RRM(Peak Repetitive Reverse Voltage) (V)
- I_R(Reverse Current)

Of these:

- Temperature, current, voltage, and leakage current are mainly extracted from PDF text / tables.
- Length, width, height, and pin count are mainly read from package drawings by the Azure VLM.
- All outputs are constrained by a Pydantic schema.

## Method

### 1. VLM for Dimension Drawings

A traditional PDF parser can extract text and tables, but the dimension symbols in a package outline often require understanding the drawing, for example:

- Package dimension symbols such as D / E / A / H / L
- Telling top view from side view
- The difference between body dimension and package envelope
- Solder footprint should not be treated as the component body size

So the project converts PDF pages to PNG images and sends them to the Azure OpenAI VLM, which identifies the actual package outline / mechanical dimensions page and extracts the dimensions.

### 2. Text Extraction for Electrical Fields

Most electrical fields are located in these datasheet sections:

- Maximum Ratings
- Electrical Characteristics
- Thermal Characteristics

So this part uses a PDF parser to extract the text, then passes it to Azure OpenAI for structured extraction.

### 3. Structured Output

Instead of only asking for "please output JSON" in the prompt, the project uses a Pydantic schema with the JSON schema strict mode of the Azure Responses API.

This prevents:

- Wrong field names
- Invalid JSON format
- Inconsistent data types
- Parsing failures caused by extra text

### 4. Validator

LLM / VLM output cannot be fully trusted as is, so a Python validator handles local post-processing, for example:

- Cleaning up number formats
- Fixing cases where the evidence and the JSON disagree
- Normalizing units and numbers
- Normalization before the evaluator compares text

## Accuracy Results

Best result so far on all 10 PDFs (100 fields in total):

```text
Full accuracy: 93/100 = 93.0%
```

The remaining errors are mainly in:

- Different package definitions of width / length
- Some V_F fields where the specbook records only one condition, but the model extracts the full table
- Judging body dimension vs. overall package envelope in some package drawings

These errors could be further reduced with a second-pass critic or more detailed package rules.

## Token / Cost Tracking

After each Azure OpenAI call, `azure_backend.py` writes the usage to:

```text
output/usage_log.jsonl
```

Example format:

```json
{
  "time": "2026-05-28T16:23:04",
  "task": "electrical_text",
  "part_number": "BAS16",
  "input_tokens": 2836,
  "output_tokens": 321,
  "total_tokens": 3157
}
```

The Streamlit app reads this file, sums up the tokens, and estimates the cost.

- Token counts come from Azure API usage.
- Cost is estimated from the currently configured model prices.
- If the cache skips already-processed data, no new token usage is added.

## Design Trade-offs

Instead of sending entire PDFs to the VLM by brute force, the project uses a hybrid strategy:

- Local PDF parser: extracts text and pages cheaply and quickly
- Azure VLM: reads package outline / dimension drawings
- Python validator: deterministic post-processing
- Evaluator: measures accuracy

This approach achieves all of the following:

- Uses a VLM for drawing information that traditional parsers struggle with
- Keeps token costs under control
- Keeps JSON output stable
- Produces a reproducible accuracy report

## Known Limitations

- VLM output is still somewhat random, so re-running may cause small changes in accuracy.
- Some package dimension definitions are ambiguous, such as body size vs. overall envelope.
- The Azure usage log only records runs that actually call the API; results skipped by the cache add no tokens.
- The WebApp is currently a local demo, without user permissions, a database, or cloud deployment.

## Conclusion

This project completes a local workflow from datasheet PDFs to a structured specbook, integrating Azure OpenAI VLM, structured output, a validator, an accuracy evaluator, and a Streamlit WebApp.

Achieved so far:

- VLM dimension drawing parsing: done
- Structured JSON: done
- Batch processing of 10 PDFs: done
- Accuracy: 93/100 = 93.0%
- Local WebApp demo: done
