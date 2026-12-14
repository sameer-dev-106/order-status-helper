# Order Status Helper

A JavaScript utility that summarizes an order's payment status, shipping status, item quantity, and whether the order requires attention.

This project is part of the [roadmap.sh JavaScript Projects](https://roadmap.sh/projects/js-order-status-helper).

## Features

- Checks whether an order has been paid.
- Checks whether an order has been shipped.
- Generates a delivery message based on shipping status.
- Identifies orders that need attention.
- Calculates the total item quantity instead of counting item rows.
- Generates a structured order summary.

## Functions

### 1. `isPaid(order)`

Checks whether the payment status of an order is `"paid"`.

- **Input:** An order object.
- **Output:** `true` if the order is paid; otherwise, `false`.

### 2. `hasShipped(order)`

Checks whether the shipping status of an order is `"shipped"`.

- **Input:** An order object.
- **Output:** `true` if the order has shipped; otherwise, `false`.

### 3. `getDeliveryMessage(order)`

Generates a delivery message based on the shipping status.

- **Input:** An order object.
- **Output:**
  - If shipped, returns a message containing the estimated delivery date.
  - Otherwise, returns `"Order has not shipped yet."`.

### 4. `needsAttention(order)`

Checks whether an order requires attention based on its payment and shipping status.

- **Input:** An order object.
- **Output:** `true` if the order is unpaid or has not shipped; otherwise, `false`.

### 5. `createOrderSummary(order)`

Creates a summary of the order using the other helper functions.

- **Input:** An order object.
- **Output:** An object containing:
  - `id`: Order ID.
  - `customerName`: Customer's name.
  - `paid`: Payment status.
  - `shipped`: Shipping status.
  - `itemCount`: Total quantity of items.
  - `deliveryMessage`: Shipping message.
  - `needsAttention`: Whether the order requires attention.

## Code

```javascript
const isPaid = (order) => order.payment.status === "paid";

const hasShipped = (order) => order.shipping.status === "shipped";

const getDeliveryMessage = (order) => {
  if (hasShipped(order)) {
    return `Order shipped. Estimated delivery: ${order.shipping.estimatedDelivery}.`;
  }

  return "Order has not shipped yet.";
};

const needsAttention = (order) => !isPaid(order) || !hasShipped(order);

const createOrderSummary = (order) => {
  let itemCount = 0;

  for (const item of order.items) {
    itemCount += item.quantity;
  }

  return {
    id: order.id,
    customerName: order.customer.name,
    paid: isPaid(order),
    shipped: hasShipped(order),
    itemCount,
    deliveryMessage: getDeliveryMessage(order),
    needsAttention: needsAttention(order),
  };
};

const order = {
  id: "ORD-1001",
  customer: {
    name: "Ava Stone",
    email: "ava@example.com",
  },
  payment: {
    status: "paid",
  },
  shipping: {
    status: "shipped",
    estimatedDelivery: "2026-06-18",
  },
  items: [
    { name: "Notebook", quantity: 2 },
    { name: "Pen Set", quantity: 1 },
  ],
};

console.log(createOrderSummary(order));
console.log(isPaid(order));
console.log(hasShipped(order));

const pendingOrder = {
  ...order,
  payment: { status: "unpaid" },
  shipping: { status: "processing", estimatedDelivery: "2026-06-18" },
};

console.log(needsAttention(pendingOrder));
console.log(getDeliveryMessage(pendingOrder));
```

## Expected Output

```text
{
  id: "ORD-1001",
  customerName: "Ava Stone",
  paid: true,
  shipped: true,
  itemCount: 3,
  deliveryMessage: "Order shipped. Estimated delivery: 2026-06-18.",
  needsAttention: false
}
true
true
true
Order has not shipped yet.
```

## How to Run

1. Clone this repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Navigate to the project folder:

   ```bash
   cd order-status-helper
   ```

3. Run the JavaScript file using Node.js:

   ```bash
   node index.js
   ```

## Concepts Practiced

- JavaScript Functions
- Arrow Functions
- Objects and Nested Objects
- Property Access
- Conditional Statements
- Ternary Operator
- Logical OR (`||`) and NOT (`!`) Operators
- `for...of` Loop
- Accumulator Pattern
- Object Spread Syntax
- Function Reusability

## Project Reference

[roadmap.sh - Order Status Helper](https://roadmap.sh/projects/js-order-status-helper)

---

**Built with JavaScript**.
