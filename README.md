# Medical Report Analyzer

This is an experimental Machine Learning project designed to analyze medical text and provide classification insights. It's built using Streamlit for the user interface and Hugging Face Transformers for the underlying classification model.

## Features

-   **Text Extraction:** Processes PDF and image files to extract text.
-   **Zero-Shot Classification:** Classifies extracted text into user-defined categories without prior training on those categories.
-   **Interactive UI:** A user-friendly web interface for inputting text/files and defining classification labels.
-   **PDF Report Generation:** Generates a structured PDF report summarizing the analysis.

## Disclaimer

**This application is an experimental ML project. The analysis provided is for informational purposes only and should not be considered medical advice. Always consult a qualified healthcare professional for diagnosis and treatment.**

## Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd Medical-Report-Analyzer
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: .\venv\Scripts\activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Install Tesseract OCR:**
    This project uses `pytesseract`, which requires the Tesseract OCR engine to be installed on your system. Follow the instructions for your operating system:
    -   **Windows:** Download the installer from [Tesseract-OCR GitHub](https://tesseract-ocr.github.io/tessdoc/Downloads.html).
    -   **macOS:** `brew install tesseract`
    -   **Linux:** `sudo apt-get install tesseract-ocr`

    You might also need to add Tesseract to your system's PATH environment variable if `pytesseract` cannot find it automatically.

## Usage

1.  **Run the Streamlit application:**
    ```bash
    streamlit run app.py
    ```

2.  Open your web browser to the address provided by Streamlit (usually `http://localhost:8501`).

3.  Input your medical text or upload a file, define your classification labels, and click "Analyze Report" to generate the analysis and PDF report.

## Contributing

Contributions are welcome! Please feel free to open issues or submit pull requests.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.
