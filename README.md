# Email List Validator & Cleaner

A lightweight CLI tool designed to sanitize and validate large email contact lists.

## 📌 What It Does (Business Value)
High bounce rates can ruin marketing campaigns. This tool processes raw, unorganized text files and extracts only the valid, unique email addresses.
*   **Improves Deliverability:** Filters out broken or incorrectly formatted emails.
*   **Deduplication:** Ensures you never send the same message to a contact twice.
*   **Clean Output:** Generates a sanitized list ready to be imported into any CRM or email marketing software.

## ⚙️ Under the Hood (Technical Architecture)
*   **Pattern Matching:** Utilizes optimized Regular Expressions (Regex) for strict syntax validation.
*   **I/O Efficiency:** Streams data processing to handle massive text files with minimal RAM usage.
