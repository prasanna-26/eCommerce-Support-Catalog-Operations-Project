# eCommerce Support & Catalog Operations Project

## Overview
This project demonstrates an end-to-end **eCommerce Support / Catalog Operations** workflow using Shopify-style product data. It focuses on operational and technical tasks commonly handled by eCommerce support teams, including product data cleaning, SKU standardization, catalog accuracy checks, Shopify bulk upload preparation, and workflow documentation.

The objective is to transform messy, real-world product data into a **Shopify-ready catalog** while following best practices used by eCommerce operations teams.

---

## Tools Used
- Excel / Google Sheets
- CSV files
- Shopify (Bulk Product Upload format)

---


---

## Workflow Overview

### Step 1: Raw Data Intake
- Ingested a raw dataset with 5,200+ product records.
- Data contained missing prices, inconsistent attribute formats, non-standard SKUs, and incomplete categories.

---

### Step 2: Data Cleaning & Standardization
- Standardized RAM and storage formats.
- Resolved missing categories using product name logic.
- Preserved missing prices for validation instead of making assumptions.

---

### Step 3: SKU Standardization
- Designed and applied a structured SKU convention:

#<BRAND>-<CATEGORY>-<RAM>-<STORAGE>-<CONDITION>

- Generated standardized SKUs to ensure consistency across systems.

---

### Step 4: Catalog Accuracy & Exception Reporting
- Implemented pricing, inventory, and attribute completeness checks.
- Flagged products with missing prices, out-of-stock inventory, or incomplete attributes.
- Produced an exception report to support cross-team escalation.

---

### Step 5: Shopify Bulk Upload Preparation
- Mapped cleaned data to Shopify-required CSV fields.
- Generated valid product handles.
- Excluded products with missing prices from upload files.
- Validated SKUs, prices, and inventory prior to export.

---

### Step 6: Collections & Metafields Logic
- Supported automated Shopify collections using Product Type and Tags.
- Documented metafield usage for product specifications such as RAM, storage, and condition.

---

### Step 7: SOP Documentation
- Documented a repeatable workflow covering data intake, validation, exception handling, and Shopify uploads.
- Designed the SOP to support weekly catalog maintenance and operational handoffs.

---

## Business Impact
- Improved product catalog consistency by standardizing attributes and SKUs across 5,000+ products.
- Reduced Shopify bulk upload errors by validating pricing, inventory, and required fields before upload.
- Prevented incomplete or unpublished product listings by excluding items with missing pricing.
- Enabled scalable weekly catalog operations through documented SOPs and exception reporting.
- Improved cross-team efficiency by clearly flagging issues for pricing, inventory, and catalog teams.

---

## Notes
- This project reflects real-world eCommerce support and catalog operations workflows.
- No pricing assumptions were made; all missing prices were flagged and handled through exception reporting.

---

## How to Reproduce
1. Open the raw product CSV in Excel.
2. Clean and standardize product attributes.
3. Generate standardized SKUs.
4. Run catalog accuracy checks and generate an exception report.
5. Prepare and validate the Shopify bulk upload CSV.
6. Follow the documented SOP for ongoing catalog maintenance.
