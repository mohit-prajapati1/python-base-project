# python-base-project

## Transaction processing

The application processes a daily export named `transactions.txt`. Each record contains:

| Field | Meaning |
| --- | --- |
| Transaction ID | Unique transaction identifier |
| Amount | Transaction amount |
| Status | `SUCCESS` or `FAILED` |

Calculate the total amount for records with `SUCCESS` status and identify malformed
records that do not contain valid transaction data.