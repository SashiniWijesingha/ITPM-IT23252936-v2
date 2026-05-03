# Test Automation Runner

This repository contains a single Python script, `test_automation.py`, that runs browser-based frontend checks from an Excel workbook and writes the results back into the same file.

## Requirements

- Windows 10 or later
- Python 3.10 or newer
- Microsoft Excel workbook with the test cases
- Internet access if you want to test the live default frontend

The script uses these Python packages:

- `playwright`
- `openpyxl`

## Install

Open PowerShell in the repository folder and run:

```powershell
py -m pip install --upgrade pip
py -m pip install playwright openpyxl
py -m playwright install chromium
```

The last command installs the Chromium browser that Playwright needs to automate the UI.

## Run the tests

Use the Excel file that contains your test cases and the sheet name from that workbook. Based on the files in this repo, a working command is:

```powershell
py test_automation.py --excel "C:\Users\saime\source\repos\ITPM_Assignnment\Assignment 1 - Test cases.xlsx" --sheet " Test cases" --headless
```

If you want to watch the browser while the tests run, remove `--headless`:

```powershell
py test_automation.py --excel "C:\Users\saime\source\repos\ITPM_Assignnment\Assignment 1 - Test cases.xlsx" --sheet " Test cases"
```

## What the script does

- Reads the input text from the Excel workbook.
- Sends each row to the frontend at the default URL: `https://www.pixelssuite.com/chat-translator`.
- Reads the generated output from the page.
- Writes the actual output and pass/fail status back into the workbook.

By default, the script updates the same Excel file you pass in. If you want to save results to another file, use `--output`.

## Useful options

- `--url` changes the frontend URL.
- `--sheet` selects a worksheet name.
- `--input-col`, `--expected-col`, `--actual-col`, and `--status-col` override column detection if your workbook uses different headers.
- `--wait-ms`, `--retries`, and `--retry-wait-ms` adjust how long the script waits for the UI to update.
- `--keep-open` keeps the browser open when you are not running headless.

## Common issues

- If Playwright says a browser is missing, run `py -m playwright install chromium` again.
- If the workbook is not found, make sure the path passed to `--excel` is correct.
- If the sheet name is wrong, check the exact worksheet name in Excel, including leading or trailing spaces.
- If the frontend URL changes, pass the new value with `--url` or set the `FRONTEND_URL` environment variable.

## Example with a custom URL

```powershell
$env:FRONTEND_URL = "https://example.com"
py test_automation.py --excel "C:\Users\saime\source\repos\ITPM_Assignnment\Assignment 1 - Test cases.xlsx" --sheet " Test cases" --headless
```
