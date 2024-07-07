# HTML to LaTeX to PDF Converter Wiki

Welcome to the HTML to LaTeX to PDF Converter wiki. This page provides comprehensive documentation for the project, covering everything from installation to advanced usage and development guidelines.

## Table of Contents

1. [Quick Start](#quick-start)
   - [Installation Guide](#installation-guide)
   - [Basic Usage](#basic-usage)
   - [Configuration](#configuration)
2. [User Guide](#user-guide)
   - [Understanding the Conversion Process](#understanding-the-conversion-process)
   - [Input File Requirements](#input-file-requirements)
   - [Output File Structure](#output-file-structure)
   - [Troubleshooting Common Issues](#troubleshooting-common-issues)
3. [Advanced Topics](#advanced-topics)
   - [Customizing LaTeX Output](#customizing-latex-output)
   - [Handling Complex HTML Structures](#handling-complex-html-structures)
   - [Performance Optimization](#performance-optimization)
4. [Developer Documentation](#developer-documentation)
   - [Project Architecture](#project-architecture)
   - [Contributing Guidelines](#contributing-guidelines)
   - [Code Style Guide](#code-style-guide)
   - [Testing Framework](#testing-framework)
5. [Additional Resources](#additional-resources)
   - [FAQ](#faq)
   - [Changelog](#changelog)
   - [Roadmap](#roadmap)
6. [Community and Support](#community-and-support)
   - [Reporting Issues](#reporting-issues)
   - [Feature Requests](#feature-requests)
   - [Community Guidelines](#community-guidelines)

## Quick Start

### Installation Guide

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/html-to-latex-pdf-converter.git
   cd html-to-latex-pdf-converter
   ```

2. Install required Python packages:
   ```
   pip install beautifulsoup4 html2text
   ```

3. Install Pandoc from [https://pandoc.org/installing.html](https://pandoc.org/installing.html)

4. Install a LaTeX distribution:
   - Windows: [MiKTeX](https://miktex.org/download)
   - Linux/macOS: [TeX Live](https://www.tug.org/texlive/)

### Basic Usage

1. Place your ZIP files containing HTML documents in the `input` folder.
2. Run the script:
   ```
   python html_to_latex_converter.py
   ```
3. Check the `output` folder for results.

### Configuration

Adjust the `pdflatex` path in the `latex_to_pdf` function if it's not in your system's PATH.

## User Guide

### Understanding the Conversion Process

The conversion process follows these steps:
1. Extract HTML from ZIP file
2. Convert HTML to Markdown
3. Convert Markdown to LaTeX
4. Generate PDF from LaTeX

### Input File Requirements

- ZIP files containing HTML documents
- HTML files should be well-formed
- Images and other resources are currently not supported

### Output File Structure

For each input ZIP file, the output will be:
```
output/
    [ZipFileName]/
        [ZipFileName].tex
        [ZipFileName].pdf
        debug/
            [ZipFileName].html
            [ZipFileName].md
            [ZipFileName]_input.md
```

### Troubleshooting Common Issues

- **Pandoc not found**: Ensure Pandoc is installed and in your system PATH
- **pdflatex not found**: Check LaTeX installation and update the path in the script
- **Conversion fails**: Check debug files for intermediate outputs

## Advanced Topics

### Customizing LaTeX Output

To customize LaTeX output, modify the `markdown_to_latex` function. You can add LaTeX packages or adjust the Pandoc command.

### Handling Complex HTML Structures

For complex HTML structures, you may need to enhance the HTML to Markdown conversion. Consider using more advanced HTML parsing techniques in the `html_to_markdown` function.

### Performance Optimization

For large files or batch processing, consider:
- Implementing multiprocessing
- Using a more efficient HTML parser
- Optimizing file I/O operations

## Developer Documentation

### Project Architecture

The project consists of several key functions:
- `extract_html_from_zip`: Extracts HTML from ZIP files
- `html_to_markdown`: Converts HTML to Markdown
- `markdown_to_latex`: Converts Markdown to LaTeX using Pandoc
- `latex_to_pdf`: Generates PDF from LaTeX using pdflatex

### Contributing Guidelines

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a new Pull Request

### Code Style Guide

- Follow PEP 8 guidelines
- Use meaningful variable and function names
- Add comments for complex logic
- Write docstrings for functions

### Testing Framework

Currently, the project doesn't have automated tests. Contributions to add unit tests using pytest would be welcome.

## Additional Resources

### FAQ

Q: Can this handle multiple HTML files in a ZIP?
A: Currently, it processes only the first HTML file found.

Q: Does it support images?
A: Not at the moment. This is a planned feature for future releases.

### Changelog

- v0.1.0 (current): Initial release with basic HTML to PDF conversion

### Roadmap

- Add support for images
- Implement batch processing with multiprocessing
- Create a user interface (GUI or web-based)

## Community and Support

### Reporting Issues

Please report issues on the GitHub Issues page with a detailed description and steps to reproduce.

### Feature Requests

Feature requests are welcome. Please use the GitHub Issues page and label them as 'enhancement'.

### Community Guidelines

- Be respectful and inclusive
- Provide constructive feedback
- Help others in the community

---

We welcome contributions to both the project and this wiki. If you find any errors or have suggestions for improvement, please don't hesitate to make changes or reach out to the maintainers.

Happy converting!