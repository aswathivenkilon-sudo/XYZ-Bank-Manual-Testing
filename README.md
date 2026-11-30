# XYZ Bank – Manual Testing

Manual testing of the XYZ Bank demo banking application ([GlobalSQA Banking Project](https://www.globalsqa.com/angularJs-protractor/BankingProject/)), covering both customer and bank manager workflows. The project includes test planning, test case design and execution, requirement traceability, defect reporting, and sign-off.

**Tested by:** Aswathi V | **Reviewed by:** Greeshma | **Duration:** November – December 2025

## Tools and Technologies

| Area | Tools |
|---|---|
| Testing type | Manual functional testing |
| Test documentation | Excel, Word |
| Browser / OS | Chrome on Windows |

## Scope

Ten pages and modules were tested: Home Page, Customer Login, Bank Manager Home, Customer Welcome, Transactions, Deposit, Withdrawal, Add Customer, Open Account and Customers.

Testing covered functional checks, input validation, navigation, URL checking and layout.

Out of scope: security testing, compatibility testing and retesting after bug fixes.

## Results

| Metric | Count |
|---|---|
| Test cases executed | 102 |
| Passed | 77 |
| Failed | 25 |
| Defects logged | 25 (3 Critical, 9 Blocker, 9 Major, 4 Minor) |

| Feature | Test cases | Defects |
|---|---|---|
| Home Page | 5 | 1 |
| Customer Login Page | 8 | 3 |
| Bank Manager Home Page | 6 | 1 |
| Customer Welcome Page | 7 | 0 |
| Transactions Page | 8 | 3 |
| Deposit Page | 16 | 3 |
| Withdrawal Page | 14 | 3 |
| Add Customer Page | 13 | 4 |
| Open Account Page | 14 | 3 |
| Customers Page | 11 | 4 |

## Sample Defects Found

- No password field on the customer login page
- Customer name and postcode fields accept any characters and have no length limit
- A duplicate account in the same currency can be created
- The transactions table has no balance column and no debit/credit filter
- The customers page does not show account balances

## Repository Contents

- `Test_Plan_Document.docx` – objectives, scope, entry/exit criteria, schedule, risks
- `Test_Summary_Report.docx` – metrics, defect summary, conclusion
- `Test_Signoff_Document.docx` – conditional sign-off with defect summary
- `Test_cases_-_Mini_project.xlsx` – test cases, RTM, defect report, test report

The workbook has these sheets: Cover Page, Features, Testcase Preparation, RTM, Defect Report, Test Report.

## What This Project Demonstrates

- Writing a test plan, summary report and sign-off document
- Designing test cases with preconditions, steps, test data and expected results
- Mapping requirements to test cases in a Requirement Traceability Matrix
- Logging defects with severity, priority and status
- Giving a conditional sign-off based on open high-severity defects

## Contact

Aswathi V | aswathivenkilon@gmail.com | Kerala, India
