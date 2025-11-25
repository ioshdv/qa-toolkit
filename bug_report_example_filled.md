# Bug Report – Filled Example (English)

**Summary / Title**  
Quantity selector allows negative values using keyboard on product page

**Affected Feature / Module**  
Product Detail Page – Quantity Selector

### Classification

**Severity**: Major  
**Priority**: High

### Environment

- **OS**: Windows 11 / macOS 15 / Android 14
- **Device / Model**: Desktop + Samsung Galaxy S23
- **Browser**: Chrome 131, Firefox 132, Edge 131
- **App Version / Build**: Web – v6.8.0 (Build 6809)
- **Language / Locale**: English – US / Spanish – Mexico
- **URL / Screen**: https://shop.example.com/product/77442

### Steps to Reproduce

**Preconditions**  
Product has stock (> 20 units)

**Steps**

1. Go to https://shop.example.com/product/77442
2. Locate the quantity input field with + / – buttons
3. Click the “–” button repeatedly until quantity = 1
4. Press the down arrow key on keyboard (or click “–” again)

**Actual Result**  
Quantity becomes 0 → -1 → -2 → etc. User can add negative quantities to cart and proceed to checkout.

**Expected Result**

- Minus button disabled at 1
- Input has min="1" attribute
- Quantity never goes below 1

**Workaround**  
None

### Supporting Material

- `negative-quantity.mp4` (10-second screen recording)
- `quantity-input-inspect.png` (no min attribute)
- `cart-negative-items.png`

**Test Data**  
Product ID: 77442 – Wireless Mouse  
Stock: 150 units

### Tracking (managed by the tool – do NOT fill manually)

**Status**: New  
**Assigned to**: Frontend Team

---

Reported by: Josh Dev.
Date: 2025-11-25
