# FileSure – Company Intelligence Workspace

**Search. Validate. Compare. Manage.**

FileSure is a browser-based company intelligence workspace designed to search, validate, compare and manage Indian company records using CSV files.

🌐 **Live Website:** [https://harishmurugaiyan.github.io/filesure/](https://harishmurugaiyan.github.io/filesure/)

## Application Preview

![FileSure Dashboard](filesure-dashboard.png)

## Features

- **Smart Company Search:** Search using company names, previous names and CIN numbers.
- **Fuzzy Matching:** Strict, balanced and broad search modes. Common words such as "Private" and "Limited" are ignored when matching names.
- **Advanced Filters:** Filter records by company status, state/UT and incorporation year.
- **Sorting and Pagination:** Organize records and browse company information efficiently.
- **Company Details:** View detailed company information and discover similar company names.
- **Company Comparison:** Compare up to three companies side by side.
- **CSV Import:** Upload CSV files and validate company records.
- **Duplicate Management:** Identify duplicate CINs and skip or overwrite existing records.
- **CSV Export:** Export filtered results, complete datasets and rejected records.
- **Recent Activity:** Access recently searched and viewed companies.
- **Responsive Interface:** Use the application on desktop, tablet and mobile devices.

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)
- CSV Parsing and Validation
- Browser Local Storage
- GitHub Pages

## Getting Started

### Use the Live Website

Visit the application:

**[Open FileSure](https://harishmurugaiyan.github.io/filesure/)**

No installation or account is required.

### Run Locally

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.
4. Search the built-in illustrative sample records or select **Import CSV** to use your own dataset.

For the optional local CSV loading feature, serve the project folder using a local web server and place `companies.csv` alongside `index.html`.

## CSV Import Format

FileSure supports the following CSV columns:

| Column | Required | Description |
|---|---|---|
| `company_number` | Yes | Company CIN |
| `name` | Yes | Company name |
| `old_name` | No | Previous company name |
| `state` | No | Indian state or Union Territory |
| `incorporated` | No | Incorporation date |
| `status` | No | Company status |
| `paid_up_capital_inr` | No | Paid-up capital in INR |

### Example CSV Header

```csv
company_number,name,old_name,state,incorporated,status,paid_up_capital_inr
```

### Download CSV Template

Use the ready-made template to prepare your own company records:

📥 **[Download companies-template.csv](companies-template.csv)**

### Import Limits

- Maximum file size: 10 MB.
- Maximum data rows: 50,000.
- Required fields: Company CIN and company name.
- Duplicate records can be skipped or overwritten.

## Data Validation

FileSure performs basic format and consistency checks, including:

- CIN format validation.
- Company name validation.
- Indian state and Union Territory recognition.
- Incorporation date validation.
- Future-date rejection.
- Non-negative paid-up capital validation.
- Company status normalization.
- Duplicate CIN detection.
- Rejection reporting for invalid CSV rows.

**Important:** These checks validate data format and basic consistency. They do not confirm that a company exists or that its information is accurate.

## Privacy and Data Handling

- Company records are processed locally in the browser.
- Uploaded CSV data is not sent to a FileSure backend.
- Imported records remain in the current browser page session and are not permanently saved by the application. Export your data as CSV to retain changes.
- Recent searches and viewed company names and CINs are stored in browser local storage.
- Recent activity can be cleared using the **Clear** option.
- The public GitHub repository and hosted website are accessible to everyone.

Do not upload confidential or sensitive company records to this public repository.

## Important Disclaimer

The built-in sample company records are fictional and provided for demonstration and testing purposes only. They are not official Ministry of Corporate Affairs (MCA) records.

FileSure does not independently verify company information against MCA databases or provide official company-status confirmation.

## Deployment

This project is hosted using **GitHub Pages**.

- **GitHub Repository:** [HarishMurugaiyan/filesure](https://github.com/HarishMurugaiyan/filesure)
- **Live Website:** [FileSure – Company Intelligence Workspace](https://harishmurugaiyan.github.io/filesure/)

## Author

**Harish Murugaiyan**

GitHub: [@HarishMurugaiyan](https://github.com/HarishMurugaiyan)

---

*FileSure – A simple and efficient workspace for managing company records.*
