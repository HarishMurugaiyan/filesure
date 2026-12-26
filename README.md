# FileSure – Company Intelligence Workspace

**Search. Validate. Compare. Manage.**

FileSure is a browser-based company intelligence workspace designed to search, validate, compare and manage Indian company records using CSV files.

🌐 **Live Website:** https://harishmurugaiyan.github.io/filesure/

## Features

- **Smart Company Search:** Search using company names, previous names and CIN numbers.
- **Fuzzy Matching:** Strict, balanced and broad search modes. Words such as "Private" and "Limited" are ignored when matching names.
- **Advanced Filters:** Filter records by company status, state/UT and incorporation year.
- **Sorting and Pagination:** Organize records and browse large datasets.
- **Company Details:** View company information and discover similar company names.
- **Company Comparison:** Compare up to three companies side by side.
- **CSV Import:** Upload and validate company records.
- **Duplicate Management:** Skip or overwrite duplicate CIN records.
- **CSV Export:** Export filtered results, complete datasets and rejected records.
- **Recent Activity:** Access recently searched and viewed records.

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)
- CSV Parsing and Validation
- Browser Local Storage
- GitHub Pages

## Getting Started

### Use the Live Website

Visit:

https://harishmurugaiyan.github.io/filesure/

No installation is required.

### Run Locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.
4. Search the 600 built-in sample companies, or select **Import CSV** to use your own data.

For the optional local CSV loading feature, serve the folder through a local web server and place `companies.csv` alongside `index.html`.

## CSV File Format

The following columns are supported:

| Column | Required | Description |
|---|---|---|
| company_number | Yes | Company CIN |
| name | Yes | Company name |
| old_name | No | Previous company name |
| state | No | State or Union Territory |
| incorporated | No | Incorporation date (`YYYY-MM-DD` or `DD-MM-YYYY`; slashes also work) |
| status | No | Company status |
| paid_up_capital_inr | No | Paid-up capital in INR |

Example header:

```csv
company_number,name,old_name,state,incorporated,status,paid_up_capital_inr
```

The application supports CSV files up to 10 MB and 50,000 data rows.

## Data Validation

FileSure performs basic format and consistency checks, including:

- CIN format validation.
- Company name validation.
- Indian state and Union Territory recognition.
- Incorporation date validation.
- Non-negative paid-up capital validation.
- Company status normalization.
- Duplicate CIN detection.

**Note:** Format validation does not establish that a company exists or that its details are accurate.

## Privacy and Data Handling

- Company records are processed locally in the browser.
- Uploaded CSV data is not sent to a FileSure backend.
- Imported records are kept only while the page is open. Export them as CSV to keep your changes.
- Recent searches and viewed company names and CINs are stored in browser local storage until you select **Clear** under "Recent searches".
- Publicly hosted website files and the public repository are accessible to everyone.

Do not upload confidential or sensitive company records to a public repository.

## Important Disclaimer

The built-in sample company records are fictional and provided for demonstration purposes only. They are not official Ministry of Corporate Affairs (MCA) records.

FileSure does not independently verify company information against MCA databases.

## Deployment

This project is hosted using **GitHub Pages**.

Repository: https://github.com/HarishMurugaiyan/filesure

Live Demo: https://harishmurugaiyan.github.io/filesure/

## Author

**Harish Murugaiyan**

GitHub: https://github.com/HarishMurugaiyan

---

*FileSure – A simple and efficient workspace for managing company records.*
