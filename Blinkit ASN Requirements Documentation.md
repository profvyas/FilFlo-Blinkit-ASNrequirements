# Blinkit ASN Payload Details

## ASN Payload Structure

This the info required to send payload to the blinkit team for asn - 

### Core Order Information
- **po_number** (string): Original purchase order number
- **invoice_number** (string): Generated invoice number
- **invoice_date** (string): Invoice generation date (YYYY-MM-DD format)
- **delivery_date** (string): Expected delivery date (YYYY-MM-DD format)

### Financial Information
- **basic_price** (number): Total basic price
- **landing_price** (number): Total landing price
- **quantity** (string): Total fulfilled quantity
- **item_count** (string): Number of items with fulfilled quantity

### Tax Distribution (Order Level)
Array of tax objects containing:
- **gst_type** (string): "IGST", "CGST", or "SGST"
- **gst_percentage** (number): Tax percentage
- **gst_total** (number): Total tax amount
- **taxable_value** (number): Taxable amount

### Item Details
For each product with fulfilled quantity > 0:

#### Basic Item Information
- **item_id** (string): Blinkit SKU code
- **sku_code** (string): Internal SKU code
- **sku_description** (string): Same as SKU code
- **batch_number** (string): Batch number for the product
- **quantity** (number): Fulfilled quantity (adjusted for case size)
- **hsn_code** (string): HSN code
- **upc** (string|null): Universal Product Code (optional)

#### Pricing Information
- **mrp** (number): Maximum Retail Price (adjusted for case size)
- **unit_discount_amount** (string): Discount per unit
- **unit_discount_percentage** (string): Discount percentage
- **unit_basic_price** (number): Basic price per unit
- **unit_landing_price** (string): Landing price per unit

#### Date Information
- **expiry_date** (string): Product expiry date (YYYY-MM-DD format)
- **mfg_date** (string): Manufacturing date (YYYY-MM-DD format)

#### Tax Information (Item Level)
- **tax_distribution** (object): Object containing:
  - **cgst_percentage** (number): CGST percentage (0.0 for inter-state)
  - **sgst_percentage** (number): SGST percentage (0.0 for inter-state)
  - **igst_percentage** (number): IGST percentage (0.0 for intra-state)
  - **cess_percentage** (number): Always 0.0
  - **additional_cess_value** (number): Always 0.0

#### Unit of Measure
- **uom** (object): Object containing:
  - **unit** (string): "KG"
  - **value** (number): 1

#### Additional Fields
- **code_category** (string): Empty string
- **codes** (array): Empty array
- **no_of_packages** (string): "0"

### Supplier Details
- **gstin** (string): Supplier GST number
- **name** (string): Supplier company name
- **supplier_address** (object): Supplier address containing:
  - **address_line_1** (string): Primary address line
  - **address_line_2** (string): Secondary address line
  - **city** (string): City name
  - **state** (string): State name
  - **postal_code** (string): Postal code

### Buyer Details
- **gstin** (string): Customer's GST number

### Shipment Details
- **ewaybill_number** (string|null): E-way bill number
- **delivery_type** (string): "COURIER"
- **delivery_partner** (string|null): Shipping partner name
- **delivery_tracking_code** (string|null): AWB number

## Complete Payload Structure

```json
{
  "po_number": "string",
  "invoice_number": "string",
  "invoice_date": "string",
  "delivery_date": "string",
  "tax_distribution": [
    {
      "gst_type": "string",
      "gst_percentage": "number",
      "gst_total": "number",
      "taxable_value": "number"
    }
  ],
  "basic_price": "number",
  "landing_price": "number",
  "quantity": "string",
  "item_count": "string",
  "items": [
    {
      "item_id": "string",
      "sku_code": "string",
      "sku_description": "string",
      "batch_number": "string",
      "quantity": "number",
      "mrp": "number",
      "hsn_code": "string",
      "unit_discount_amount": "string",
      "unit_discount_percentage": "string",
      "unit_basic_price": "number",
      "unit_landing_price": "string",
      "expiry_date": "string",
      "mfg_date": "string",
      "upc": "string|null",
      "tax_distribution": {
        "cgst_percentage": "number",
        "sgst_percentage": "number",
        "igst_percentage": "number",
        "cess_percentage": "number",
        "additional_cess_value": "number"
      },
      "uom": {
        "unit": "string",
        "value": "number"
      },
      "code_category": "string",
      "codes": "array",
      "no_of_packages": "string"
    }
  ],
  "supplier_details": {
    "gstin": "string",
    "name": "string",
    "supplier_address": {
      "address_line_1": "string",
      "address_line_2": "string",
      "city": "string",
      "state": "string",
      "postal_code": "string"
    }
  },
  "buyer_details": {
    "gstin": "string"
  },
  "shipment_details": {
    "ewaybill_number": "string|null",
    "delivery_type": "string",
    "delivery_partner": "string|null",
    "delivery_tracking_code": "string|null"
  }
}
```

## Payload Example

```json
{
  "po_number": "PO123456789",
  "invoice_number": "INV-2024-001",
  "invoice_date": "2024-01-15",
  "delivery_date": "2024-01-17",
  "tax_distribution": [
    {
      "gst_type": "IGST",
      "gst_percentage": 18,
      "gst_total": 180.00,
      "taxable_value": 1000.00
    }
  ],
  "basic_price": 1000.00,
  "landing_price": 1180.00,
  "quantity": "24",
  "item_count": "2",
  "items": [
    {
      "item_id": "BLINK_ITEM_001",
      "sku_code": "PRODUCT-A-250G",
      "sku_description": "PRODUCT-A-250G",
      "batch_number": "BATCH001",
      "quantity": 12,
      "mrp": 25.00,
      "hsn_code": "12345678",
      "unit_discount_amount": "2.50",
      "unit_discount_percentage": "10.00",
      "unit_basic_price": 20.83,
      "unit_landing_price": "24.58",
      "expiry_date": "2025-01-15",
      "mfg_date": "2024-01-01",
      "upc": "1234567890123",
      "tax_distribution": {
        "cgst_percentage": 0.0,
        "sgst_percentage": 0.0,
        "igst_percentage": 18.0,
        "cess_percentage": 0.0,
        "additional_cess_value": 0.0
      },
      "uom": {
        "unit": "KG",
        "value": 1
      },
      "code_category": "",
      "codes": [],
      "no_of_packages": "0"
    },
    {
      "item_id": "BLINK_ITEM_002",
      "sku_code": "PRODUCT-B-500G",
      "sku_description": "PRODUCT-B-500G",
      "batch_number": "BATCH002",
      "quantity": 12,
      "mrp": 45.00,
      "hsn_code": "12345678",
      "unit_discount_amount": "4.50",
      "unit_discount_percentage": "10.00",
      "unit_basic_price": 38.14,
      "unit_landing_price": "45.00",
      "expiry_date": "2025-01-15",
      "mfg_date": "2024-01-01",
      "upc": null,
      "tax_distribution": {
        "cgst_percentage": 0.0,
        "sgst_percentage": 0.0,
        "igst_percentage": 18.0,
        "cess_percentage": 0.0,
        "additional_cess_value": 0.0
      },
      "uom": {
        "unit": "KG",
        "value": 1
      },
      "code_category": "",
      "codes": [],
      "no_of_packages": "0"
    }
  ],
  "supplier_details": {
    "gstin": "12ABCDE1234F1Z5",
    "name": "Sample Supplier Private Limited",
    "supplier_address": {
      "address_line_1": "123 Industrial Area",
      "address_line_2": "Sector 45, Phase II",
      "city": "Sample City",
      "state": "Sample State",
      "postal_code": "123456"
    }
  },
  "buyer_details": {
    "gstin": "07AABCB1234C1Z5"
  },
  "shipment_details": {
    "ewaybill_number": "123456789012",
    "delivery_type": "COURIER",
    "delivery_partner": "Sample Logistics",
    "delivery_tracking_code": "SL123456789"
  }
}

