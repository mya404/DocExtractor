# DocumentExtractor
AI-powered document extractor for invoices. It uses Gemini to extract fields with bounding boxes, then annotates the PDF with labeled rectangles.

## Features
- Extracts invoice fields (total, recipient, tax, sender, account number).
- Returns structured JSON via a Pydantic schema.
- Draws labeled bounding boxes on the PDF output.

## Requirements
- Python 3.14+
- A Gemini API key

## Usage
1. Place an invoice PDF named `invoice.pdf` in the project root.
2. Run the script:

```
python main.py
```

This will:
- Print extracted fields to the console.
- Produce an annotated PDF named `invoice_annotated.pdf`.

## Configuration
Edit these values in [main.py](main.py) to fit your use case:
- `file_in`: input PDF filename
- `file_out`: output annotated PDF filename
- `prompt`: extraction instructions
- `InvoiceModel`: schema for the fields you want

## Notes
- Bounding boxes are normalized to a 1000x1000 coordinate space and then scaled to the page.
- If a field is missing, the model returns `null` and a bounding box of `[0, 0, 0, 0]`.


