# Web Scraper for Headlines & Quotes

## Project Description
This Python application collects headlines and quotations from publicly accessible webpages. It uses HTTP requests to retrieve webpage content, BeautifulSoup to parse HTML elements, and file handling to save the extracted information.

## Features
- Extract webpage headlines.
- Extract quotations from blockquote elements.
- Inspect and parse HTML content.
- Clean extracted text.
- Remove duplicate entries.
- Save results in TXT format.
- Save structured results in JSON format.
- Handle HTTP errors and connection failures.

## Technologies Used
- Python 3
- Requests
- BeautifulSoup4
- JSON module
- Regular expressions
- File handling

## Requirements
Install the required external libraries:

    pip install requests beautifulsoup4

## How to Run
1. Save the program as `web_scraper.py`.
2. Install the required libraries.
3. Open the terminal in the program directory.
4. Execute:

   python web_scraper.py

5. Select headline extraction or quote extraction.
6. Enter a publicly accessible webpage URL.
7. View the extracted information.

## Output Files
The program automatically generates:
- A TXT file containing extracted information.
- A JSON file containing structured extraction results.

Both files are saved in the current working directory.

## Important Note
Extraction depends on the HTML structure of the selected webpage. Some websites use JavaScript to load content or restrict automated requests. Only scrape publicly accessible information and respect website terms, robots.txt rules, copyright and applicable usage restrictions.

## Expected Outcome
The application retrieves webpage content, extracts matching headlines or quotations, and saves the results in text and JSON formats.

## Conclusion
This project demonstrates HTTP request handling, HTML parsing, web data extraction, and structured file storage using Python.

## Author
M. Ayshwarya
