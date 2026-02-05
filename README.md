# Extract White Text from PNGs (SubtitleGrabber)

This tool extracts white text (e.g., subtitles) from the bottom area of PNG screenshots using RapidOCR. It processes images in alphabetical order and outputs the result to a text file.

## Features

- **Automated Text Extraction**: Uses RapidOCR to read text from images.
- **Preprocessing**: Automatically crops the bottom 25% of the image and applies a white color mask to improve accuracy for subtitles.
- **Text Deduplication**: Automatically removes duplicate or highly similar duplicate lines using `difflib`.
- **Batch Processing**: Processes all `.png` files in the directory in alphabetical order.

## Prerequisites

- macOS (Script is optimized for macOS environment)
- Python 3.10+

## Installation

Due to strict Python environment management on macOS, it is recommended to use a virtual environment.

1.  **Create a virtual environment:**
    ```bash
    python3 -m venv venv
    ```

2.  **Install dependencies:**
    ```bash
    ./venv/bin/pip install rapidocr_onnxruntime opencv-python onnxruntime
    ```

## Usage

1.  Place your `.png` files in the `images/` directory.
2.  Run the extraction script:
    ```bash
    ./venv/bin/python extract_text.py
    ```

## Output

-   **Console**: Prints extracted text to the terminal.
-   **File**: Appends results to `extracted_text.txt` in the format `[filename]: extracted text`.
