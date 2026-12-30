# Drawing Revision Comparison Tool{IDC}

A desktop application that compares two revisions of an engineering drawing, highlights every change it finds on both sheets, and saves the change list as a text file.

It runs on your own computer, using computer vision and a local vision-language model. Drawings are not sent to a cloud service.

## Contents

- [Abstract](#abstract)
- [Workflow diagram](#workflow-diagram)
- [Use cases](#use-cases)
- [Business requirements](#business-requirements)
- [Tech stack](#tech-stack)
- [Technologies and techniques](#technologies-and-techniques)
- [Tools](#tools)
- [Getting started](#getting-started)
- [How to use](#how-to-use)
- [Output format](#output-format)
- [Project structure](#project-structure)
- [Configuration](#configuration)
- [Testing and fine-tuning](#testing-and-fine-tuning)
- [Limitations](#limitations)

## Abstract

When an engineering drawing is revised, someone has to find and record what changed. Doing this by eye is slow, and a small change to a dimension, tolerance or note is easy to miss.

This tool automates the comparison. It reads the old and new revisions from PDF, Word or image files, extracts dimensions, geometric tolerances, surface finish marks, notes and bill of materials entries, and matches them between the sheets. Each difference is reported as added, changed or removed, together with its drawing zone.

The comparison itself is done by rule-based program code, so results appear first. A local Qwen3-VL model then reviews findings that were read from images, unknown symbols and shape changes, and flags anything doubtful for a person to check. The user reviews, edits and saves the final list.

## Workflow diagram

```mermaid
flowchart TD
    A["<b>Choose drawings</b><br/>old and new revision, or a folder"] --> B{"Stored text in PDF?"}
    B -->|"yes"| C["<b>Read PDF text</b><br/>pdfplumber"]
    B -->|"no: image or scan"| D["<b>Recognise characters</b><br/>OpenCV and shape library"]
    C --> E["<b>Build callouts</b><br/>dimensions, tolerances, notes, BOM"]
    D --> E
    E --> F["<b>Compare revisions</b><br/>align sheets, match callouts, check shapes"]
    F --> G["<b>Show the result</b><br/>highlights on both sheets"]
    G --> H{"LLM check needed<br/>and available?"}
    H -->|"yes"| I["<b>Qwen3-VL review</b><br/>confirms findings or flags doubts"]
    H -->|"no"| J["<b>User review</b><br/>check, edit or delete lines"]
    I --> J
    J --> K["<b>Save .txt or copy text</b>"]
    J -.->|"edits and deletions"| L["<b>Corrections</b><br/>remembered, used as training data"]

    style F fill:#E6F1FB,stroke:#185FA5,stroke-width:2px,color:#042C53
```

## Use cases

- **Revision checking:** see what changed between two revisions before a drawing is released.
- **Change documentation:** produce a zone-by-zone change list for change records.
- **Supplier and manufacturing review:** find changed dimensions, tolerances or notes that affect production or inspection.
- **Legacy drawings:** compare scanned or image-only drawings that have no stored text.
- **Batch comparison:** process a folder containing several parts and revisions.
- **Single drawing listing:** list the details of one drawing when there is nothing to compare it with.

## Business requirements

| ID | Requirement | How the tool meets it |
|---|---|---|
| BR-1 | Reduce manual effort in comparing revisions | Automatic extraction and comparison |
| BR-2 | Make each change easy to locate | Zone reference and highlights on both sheets |
| BR-3 | Classify changes clearly | Added, changed and removed, each with its own colour |
| BR-4 | Support common drawing formats | PDF, DOCX, TIF/TIFF, PNG, JPG, BMP, GIF and WEBP |
| BR-5 | Keep drawings confidential | Local processing with a locally hosted model |
| BR-6 | Keep a person in control | Doubtful lines are flagged, and lines can be edited or deleted |
| BR-7 | Provide a reusable record | Save as `.txt` or copy the text |
| BR-8 | Improve with use | Corrections are remembered and collected as training data |
| BR-9 | Be simple to deploy | Start script and an optional single-file Windows `.exe` |

## Tech stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | Python 3.10+ | Application and engine |
| Desktop interface | Tkinter | Side-by-side sheets and change list |
| Computer vision | OpenCV, NumPy | Character, symbol and shape analysis |
| PDF processing | pdfplumber, pypdfium2 | Text extraction and page rendering |
| Image handling | Pillow | Reading and displaying images |
| AI model | Qwen3-VL 8B Instruct | Reviewing findings and describing shape changes |
| Model runtime | Ollama 0.12.7+ | Running the model locally |
| Fine-tuning (optional) | Unsloth, TRL, Hugging Face Datasets | LoRA training of the review model |
| Packaging (optional) | PyInstaller | Windows executable |

## Technologies and techniques

- **Character recognition by shape matching:** characters in images are compared with a library of known shapes.
- **GD&T and callout extraction:** text and symbols are grouped into dimensions, tolerance frames, datums, surface finishes and notes.
- **Sheet alignment:** the shift between revisions is estimated before callouts are matched.
- **Image differencing:** the drawing lines are compared to find shape changes and to filter out text that only appears different.
- **Vision-language review:** the model re-reads cut-outs of the drawing and marks each finding as confirmed or doubtful.
- **Learning from corrections:** edits and deletions are reapplied when the same two revisions are compared again.
- **LoRA fine-tuning:** the review model can be adapted using collected corrections.

## Tools

| Tool | Used for |
|---|---|
| `START.bat` | Installs missing packages, downloads the model and starts the app |
| `BUILD_EXE.bat` | Builds `share/DrawingComparator.exe` on Windows |
| `train.py` | Testing, training data, fine-tuning and new CAD lettering |
| Ollama | Downloading and serving the local model |

## Getting started


### Requirements

- Python 3.10 or newer
- [Ollama](https://ollama.com/download) 0.12.7 or newer
- About 6.2 GB of disk space for the default model

If Ollama is not running, drawings can still be compared, but without the LLM check.

### Windows

1. Install Python, ticking **Add Python to PATH**, and install Ollama.
2. Double-click `START.bat`. The first start installs the packages and downloads the model.

### macOS and Linux

```bash
pip install -r requirements.txt
ollama pull qwen3-vl:8b-instruct
python main.py
```

On Linux, Tkinter may need to be installed separately: `sudo apt install python3-tk`.

## How to use

1. Click **Choose drawings** and select the old and new files together by holding Ctrl.
2. Click **Compare drawings**.
3. Click a line in the list to jump to that place on both sheets.
4. Check the lines, starting with **Please check**, and edit or delete where needed.
5. Wait until the status line is quiet, then click **Save .txt** or **Copy text**.

| Colour | Meaning |
|---|---|
| Green | Added |
| Orange | Changed |
| Red | Removed |

To compare a whole folder, name the files `PART_REV`, for example `1234321_00.tif` and `1234321_01.tif`.

## Output format

Each line gives the drawing zone, the type of change (`ADDED`, `CHGD` or `REMD`) and the detail:

```text
123-4321 FLANGE

123-4321 00 TO 01

(C2) REMD SURF. TEX, HFS

(B2) CHGD FLATNESS 2 SET DATUM A TO FLATNESS 2.5 SET DATUM A
```

## Project structure

```text
├── main.py            Desktop window
├── engine.py          Reading, comparing and LLM review
├── train.py           Testing, training data and LoRA fine-tuning
├── settings.json      Model names and limits
├── requirements.txt   Python packages
├── START.bat          Starts the app on Windows
├── BUILD_EXE.bat      Builds the Windows executable
├── models/            Character shapes, fonts, logo and icon
└── dataset/           Test drawings, training data and corrections
```

## Configuration

Edit `settings.json`:

| Setting | Default | Description |
|---|---|---|
| `use_llm` | `true` | Turns the LLM check on or off |
| `ollama_url` | `http://127.0.0.1:11434` | Address of the Ollama service |
| `vision_model` | `qwen3-vl:8b-instruct` | Model that looks at the drawing |
| `text_model` | `qwen3-vl:8b-instruct` | Model that reviews the change list |
| `max_picture_checks` | `40` | Maximum findings checked against the drawing |
| `timeout_seconds` | `600` | Time limit for a model reply |
| `read_whole_sheet` | not set (automatic) | `true` or `false` to always or never read whole sheets |

If the LLM check is slow, lower `max_picture_checks` or use `qwen3-vl:4b-instruct` for both models.

## Testing and fine-tuning

```bash
python train.py test          # measure accuracy and time
python train.py dataset       # build the LLM training data
python train.py lora          # fine-tune the review model
python train.py lora --undo   # return to the standard model
```

Fine-tuning is optional. It needs an NVIDIA GPU on Linux or WSL, and `pip install unsloth`.

## Limitations

- Only the first page of each file is read.
- Images must be straight and sharp, with capital letters at least about 15 pixels high.
- A callout that only moved, with the same text, is not reported.
- Results read from images can contain errors. Use a PDF with stored text where possible, and always check the result against the drawing before release.
