# SmartPOS - Business Requirements

## 1. Product Management
- Each product must have a unique SKU.
- Product must belong to a category.
- Selling price must be greater than zero.
- Inactive products cannot be sold.

## 2. Inventory Management
- Stock quantity cannot be negative.
- Stock In increases inventory.
- Sales decrease inventory.
- Product returns increase inventory when accepted.
- Every stock change must have a movement record.
- Low stock alert must be generated.

## 3. Sales Management
- One sale can contain multiple sale items.
- Quantity must be greater than zero.
- Insufficient stock prevents checkout.
- Sale must have a unique sale number.
- Completed sales cannot be edited normally.

## 4. Payment Management
- Payment methods: CASH, CARD, ONLINE.
- Payment statuses: PENDING, COMPLETED, FAILED, REFUNDED.
- Payment amount must be validated.
- Duplicate payments must be prevented.

## 5. Transaction Management
- Sale creation and stock update must be atomic.
- Failed transactions must be rolled back.
- Payment failures must not create completed sales.

## 6. Reports
- Daily sales report.
- Monthly sales report.
- Best-selling products.
- Low-stock products.
- Revenue and profit reports.