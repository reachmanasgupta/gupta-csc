# Gupta CSC

Web portal for **Gupta CSC** digital and citizen facilitation services, starting with the **Farmer ID Card Generator** and designed to expand with additional services over time.

## Current Service: Farmer ID Card Generator
- **PDF & OCR Extraction:** Reads uploaded Farmer Registration PDFs using `PDF.js` with client-side OCR fallback (`Tesseract.js`) when text layers are unavailable or scanned.
- **QR Code Generation:** Generates a QR code containing the **Farmer ID** and **Enrollment Number** (`QRCode.js`).
- **Front & Back Card Layout (`85.6mm x 54mm` CR80):**
  - **Front:** Farmer photo, Farmer ID, English & Hindi name, DOB, Gender/Category, Mobile number, Farmer type, QR code, and Enrollment number.
  - **Back:** Address, Village, State, District badge, Khet/Gata table, Total Plots count, and Total Area (`Hectare`).
- **Inline Editing & Auto-Sum:** Click any field or table cell to edit directly, add extra Khet rows (`+ Add Blank Khet Row`), and automatically recalculate **Total Area** as area values are added or edited.
- **Direct Printing:** Print-ready styling (`window.print()`) sized for standard card printing.

## Planned Future Services
- Additional CSC / cyber cafe utilities and card/document tools added modularly as new sections or routes under Gupta CSC.

## Project Structure
```text
gupta-csc/
├── index.html
└── README.md