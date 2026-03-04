# Swagger to HTML Converter

A simple Python script that transforms a Swagger/OpenAPI JSON file into a clean, modern, and responsive HTML documentation page. This is ideal for quickly generating a readable API reference without complex tools.

## Features

- **Multi-Page Documentation**: Generates an `index.html` table of contents and separate HTML files for each API tag.
- **Improved Readability**: Endpoints are grouped by tag, with summaries displayed on a new line below the path for better clarity.
- **ASCII Table Support**: Automatically detects and converts ASCII-style tables in descriptions into clean HTML tables.
- **Responsive**: Works seamlessly on desktop and mobile browsers.
- **Method Highlights**: Color-coded HTTP methods (GET, POST, PUT, DELETE) for better scannability.
- **Zero Dependencies**: Built using standard Python libraries.

## Prerequisites

- **Python 3.x**: This script requires Python 3. To install Python, follow these steps:

  ### Windows
  1. Download the latest Python installer from the official [python.org](https://www.python.org/downloads/windows/) website.
  2. Run the installer and **crucially**, check the box that says **"Add Python to PATH"** before clicking "Install Now".
  3. Open a Command Prompt (cmd) or PowerShell and verify the installation:
     ```bash
     python --version
     python -m pip --version
     ```
  4. If `pip` is not installed, you can install it using:
     ```bash
     python -m ensurepip --upgrade
     ```

  ### MacOS / Linux
  1. Most Linux distributions and modern MacOS versions come with Python and Pip. Check with:
     ```bash
     python3 --version
     python3 -m pip --version
     ```
  2. If `pip` is not installed, use your package manager (e.g., `brew install python` on MacOS, or `sudo apt install python3-pip` on Ubuntu/Debian).

## Installation

1.  Clone or download this repository.
2.  (Optional) Create and activate a virtual environment:
    ```bash
    # Windows
    python -m venv venv
    .\venv\Scripts\activate

    # MacOS / Linux
    python3 -m venv venv
    source venv/bin/activate
    ```
3.  Install dependencies (if any):
    ```bash
    pip install -r requirements.txt
    ```

## Usage

Run the script by providing the path to your Swagger JSON file:

```bash
python swagger_to_html.py path/to/your_swagger.json
```

This will generate a dedicated folder in `output/` (named after your JSON file) containing:
- `index.html`: The main landing page with a list of API groups (tags).
- `<Tag>.html`: Individual pages for each tag containing its associated endpoints.

## Example

Included in the `input/` folder is a `sample_swagger.json`. You can test the script by running:

```bash
python swagger_to_html.py input/sample_swagger.json
```

The generated documentation will be saved as `output/sample_swagger.html`.

## Versions

The following versions track the evolution of this tool:

### v1.4.0 (Latest)
- **Data Model Grouping**: Separated Data Models into "Input Models" and "Output Models" for each endpoint.
- **Improved Layout**: Moved API descriptions inside the endpoint container for visual consistency.
- **External CSS**: Moved styles to a standalone `style.css` file.
- **Versioning**: Added versions to README and generated pages.

### v1.3.0
- **Data Model Lookup**: Automatically fetches complex types from `definitions`.
- **Table of Contents**: Added clickable anchor links for easier navigation.
- **Parameter Support**: Added detailed tables for query, path, and body parameters.

### v1.2.0
- **Multi-Page Support**: Split output into `index.html` and individual tag pages.
- **ASCII Table Support**: Enhanced description parsing to render ASCII tables.

### v1.1.0
- **Industrial Theme**: Redesigned UI to match a professional, industrial look.
- **Method Highlights**: Color-coded HTTP methods.

### v1.0.0
- **Initial Release**: Basic Swagger to single-page HTML conversion.
