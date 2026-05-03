# Test Automation Project - IT23218758

## Project Overview
This is an automated testing framework for the **Pixels Suite Chat Translator** application. The project uses Playwright for browser automation and openpyxl for test case management through Excel spreadsheets.

**Project ID:** IT23218758

## Description
The test automation script automates end-to-end testing of the Pixels Suite Chat Translator frontend application. It reads test cases from Excel files, executes them against the live application, and validates the actual output against expected results.

## Features
- 🤖 **Automated Browser Testing** - Uses Playwright for reliable cross-browser automation
- 📊 **Excel-based Test Cases** - Manage test data directly from Excel spreadsheets
- 🔍 **Flexible Column Detection** - Automatically identifies test input, expected output, and actual output columns
- ✅ **Status Tracking** - Records test pass/fail status for each test case
- 🌐 **Web Application Testing** - Tests the Pixels Suite Chat Translator at https://www.pixelssuite.com/chat-translator

## Requirements
- Python 3.7+
- playwright
- openpyxl

## Installation

1. Clone or download this repository
2. Install dependencies:
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install playwright openpyxl
```

3. Install Playwright browsers:
```bash
playwright install
```

## Usage

Run the test automation script:
```bash
python IT23218758.test_automation.py
```

### Configuration
The script uses the following configurable options:
- **Excel File:** `Assignment 1 - Test cases.xlsx` (default)
- **Sheet Name:** ` Test cases`
- **Frontend URL:** https://www.pixelssuite.com/chat-translator (or set via `FRONTEND_URL` environment variable)
- **Input Column Options:** Singlish, Input, Singlish Input, Test Input, Source, Sentence, Text
- **Expected Output Column Options:** Sinhala, Expected_Output, Expected Output, Expected output, Expected, Expected Sinhala
- **Actual Output Column Options:** Actual_Output, Actual Output, Actual output, Actual
- **Status Column Options:** Status, Result

## Project Structure
```
test_automation/
├── IT23218758.test_automation.py    # Main test automation script
├── IT23218758.Requirements.txt      # Project dependencies
├── IT23218758.README.md.txt         # Original readme file
├── IT23218758.Gitrepolink.txt       # Git repository link
└── README.md                        # This file
```

## Test Case Format
Test cases should be organized in Excel files with the following columns:
- **Input Column:** Contains the Singlish input text to be translated
- **Expected Output Column:** Contains the expected Sinhala translation
- **Actual Output Column:** Will be populated by the script with actual results
- **Status Column:** Will show Pass/Fail status

## How It Works
1. Reads test cases from Excel spreadsheet
2. Launches Playwright browser and navigates to the Chat Translator application
3. For each test case:
   - Enters the input text
   - Captures the actual output
   - Compares with expected output
   - Records the test status (Pass/Fail)
4. Updates the Excel file with results

## Environment Variables
- `FRONTEND_URL` - Override the default application URL

Example:
```bash
set FRONTEND_URL=https://your-custom-url.com
python IT23218758.test_automation.py
```

## Notes
- Ensure your test Excel file follows the standard format
- The script automatically identifies the correct columns by name
- Test results are stored in the Excel file for easy tracking

## Support
For issues or questions regarding this test automation framework, please refer to the project repository or contact the project maintainer.

---
**Project ID:** IT23218758  
**Last Updated:** May 2026
