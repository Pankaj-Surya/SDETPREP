# **Week 5 Day 4 – Encapsulation, Abstraction, Polymorphism and Composition**



Week 5

Day 4 of 6



**Today's goal:** Understand the four important OOP concepts and apply them by building a maintainable payment system using TypeScript.

**Practical outcome:** Build a payment system that supports Credit Card, UPI and Net Banking without writing a large number of `if-else` conditions.

## **1. Today's 60-minute schedule**

| Time        | Topic                                                    |
| ----------- | -------------------------------------------------------- |
| 11:00–11:10 | Encapsulation, abstraction, polymorphism and composition |
| 11:10–11:25 | Implement a payment system in TypeScript                 |
| 11:25–11:40 | Real-world SDET scenario and interview questions         |
| 11:40–12:00 | Coding assignments and revision                          |

# **Part 1 – Four important OOP concepts**

## **2. Encapsulation**

**Definition:** Encapsulation means wrapping data and the methods that operate on that data inside a class, while controlling direct access to the data.

In simple words: Protect the internal data and allow access through controlled methods.

### **Real-world example: Bank account**

Imagine a bank account with a balance of ₹10,000.

You should not be able to directly change the balance to ₹1,00,000. Instead, you should deposit or withdraw money through controlled methods.

```

class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    this.balance = initialBalance;
  }

  deposit(amount: number): void {
    if (amount <= 0) {
      throw new Error("Amount must be positive");
    }

    this.balance += amount;
  }

  withdraw(amount: number): void {
    if (amount <= 0 || amount > this.balance) {
      throw new Error("Invalid withdrawal amount");
    }

    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}

const account = new BankAccount(10000);

account.deposit(2000);
account.withdraw(3000);

console.log(account.getBalance()); // 9000

```

### **What is happening?**

- `private balance` prevents direct access from outside the class.
- `deposit()` controls how money is added.
- `withdraw()` validates the withdrawal.
- `getBalance()` provides controlled access to the balance.

Without encapsulation, another part of the application could accidentally assign an invalid balance.

**SDET application:** When testing a banking or payment application, you verify that invalid amounts cannot modify account balances and that transactions follow business rules.

## **3. Abstraction**

**Definition:** Abstraction means hiding implementation details and exposing only the essential functionality.

In simple words: Show what an object can do, without exposing how it does it.

### **Real-world example: ATM**

When you withdraw money from an ATM:

1. Insert your card.
2. Enter your PIN.
3. Enter the amount.
4. Receive cash.

You don't need to know how the ATM communicates with the bank server or validates the transaction internally.

[Woman taking money out of the ATM](https://images.openai.com/static-rsc-4/GEdUyWTfNsqe2Ob9ZFkT0fY8-YG59mEnTSyUt5NLRPzUDeTLEiP9Q5tf4d-hcViM5_pLWi9Ea2pD8eL97GjT9w8p2ySpXBo5tk-Z20_RYk6FgWCt8dwaZiAvLywZdWAH70gN8qkqdeJfJ38yYj2IUxVQFy9qzNxiw9twwfvK8pqFG-zcsqfPa8s5fANma9IE?purpose=inline)

### **TypeScript example**

We can achieve abstraction using an interface.

```

interface Payment {
  pay(amount: number): void;
}

class CreditCardPayment implements Payment {
  pay(amount: number): void {
    console.log(`Paid ₹${amount} using Credit Card`);
  }
}

class UpiPayment implements Payment {
  pay(amount: number): void {
    console.log(`Paid ₹${amount} using UPI`);
  }
}

```

The interface defines **what must be implemented**.

It does not define the internal payment-processing logic.

Any class implementing `Payment` must provide a compatible `pay()` method.

### **Why is abstraction useful?**

- Hides implementation complexity.
- Reduces dependency on implementation details.
- Makes code easier to maintain.
- Makes it easier to introduce new implementations.

**SDET application:** Your automated test can interact with a common payment interface without needing to know the internal implementation of each payment provider.

## **4. Polymorphism**

**Definition:** Polymorphism means one interface or parent type can represent multiple implementations, with each implementation behaving differently.

In simple words: Same method call, different behavior.

### **Real-world example**

Consider three payment methods:

- Credit Card
- UPI
- Net Banking

All three support the `pay()` operation, but the actual payment process differs.

```

interface Payment {
  pay(amount: number): void;
}

class CreditCardPayment implements Payment {
  pay(amount: number): void {
    console.log(`Processing ₹${amount} through Credit Card`);
  }
}

class UpiPayment implements Payment {
  pay(amount: number): void {
    console.log(`Processing ₹${amount} through UPI`);
  }
}

class NetBankingPayment implements Payment {
  pay(amount: number): void {
    console.log(`Processing ₹${amount} through Net Banking`);
  }
}

function processPayment(
  payment: Payment,
  amount: number
): void {
  payment.pay(amount);
}

const creditCard = new CreditCardPayment();
const upi = new UpiPayment();
const netBanking = new NetBankingPayment();

processPayment(creditCard, 2000);
processPayment(upi, 1500);
processPayment(netBanking, 3000);

```

**Output:**

```
Processing ₹2000 through Credit Card
Processing ₹1500 through UPI
Processing ₹3000 through Net Banking
```

Notice that `processPayment()` doesn't need to know which payment method it receives.

It simply calls `pay()`.

The actual implementation is selected based on the object passed to it.

### **Why is polymorphism useful?**

Suppose tomorrow your e-commerce application introduces Wallet Payment.

You can create a new class implementing `Payment` without changing the existing `processPayment()` function.

**SDET application:** You can reuse the same test structure to verify different payment implementations while testing their individual behavior separately.

## **5. Composition**

**Definition:** Composition means building a class by combining objects of other classes instead of depending entirely on inheritance.

In simple words: Build complex functionality by combining smaller, reusable components.

### **Real-world example: Car**

A car consists of multiple components:

- Engine
- Music system
- Brakes
- Wheels

A car doesn't need to inherit from an engine or a music system. It contains these components.

[Lộ thông tin Chevrolet Spark 2018 sắp bán ra tại Việt Nam](https://images.openai.com/static-rsc-4/xSWf7YDu7P6DQ2pTR1Gi6td3eFlEpc5O3qmF7f4tzEOmxWDGaO2LNuI8bLTSrldwpZ1zQDRwLXnHfWluzkwpOuXVHpGossXQ9hZiryDoxq6mdvBHXJ-zBo_vKiT6d27abfZxhuIVX632FLpUkfTropAAGTKLxhFkBNX3O0o618A?purpose=inline)

[danhgiaxe.com](https://www.danhgiaxe.com/lo-thong-tin-chevrolet-spark-2018-sap-ban-ra-tai-viet-nam-26012?utm_source=chatgpt.com)

### **TypeScript example**

```

class Logger {
  log(message: string): void {
    console.log(`[LOG]: ${message}`);
  }
}

class EmailService {
  sendEmail(message: string): void {
    console.log(`Email sent: ${message}`);
  }
}

class OrderService {
  constructor(
    private logger: Logger,
    private emailService: EmailService
  ) {}

  placeOrder(): void {
    this.logger.log("Order placed successfully");

    this.emailService.sendEmail(
      "Your order has been confirmed"
    );
  }
}

const logger = new Logger();
const emailService = new EmailService();

const orderService = new OrderService(
  logger,
  emailService
);

orderService.placeOrder();

```

**Output:**

```
[LOG]: Order placed successfully
Email sent: Your order has been confirmed
```

Here:

- `OrderService` uses `Logger`.
- `OrderService` uses `EmailService`.
- Both components can be reused in other services.

This is composition.

### **Composition vs Inheritance**

| Inheritance                        | Composition                       |
| ---------------------------------- | --------------------------------- |
| Represents an "is-a" relationship  | Represents a "has-a" relationship |
| Uses `extends`                     | Uses object references            |
| Creates parent-child relationships | Combines independent components   |
| Can create tight coupling          | Often provides more flexibility   |

Example:

- `Admin is a User` → Inheritance.
- `OrderService has a Logger` → Composition.

**SDET application:** A Playwright framework can use composition to combine logging, API clients, test-data services and reporting utilities.

# **Part 2 – Build a payment system**

## **6. Understand the problem first**

Imagine you are developing an e-commerce application.

A customer can pay using:

1. Credit Card
2. UPI
3. Net Banking

A poor implementation might look like this:

### **Bad approach – Too many conditional statements**

```

function makePayment(
  paymentType: string,
  amount: number
): void {

  if (paymentType === "credit-card") {
    console.log("Processing credit card payment");
  } else if (paymentType === "upi") {
    console.log("Processing UPI payment");
  } else if (paymentType === "net-banking") {
    console.log("Processing net banking payment");
  } else {
    throw new Error("Invalid payment method");
  }
}

```

### **Problems with this approach**

- Every new payment method requires modifying this function.
- Conditional statements keep growing.
- Testing becomes more complicated.
- Payment logic becomes tightly coupled.
- Changes to one payment method can affect existing logic.

Let's improve this using abstraction, polymorphism and composition.

## **7. Step 1 – Create a common Payment interface**

```

interface PaymentMethod {
  pay(amount: number): boolean;
}

```

This interface defines a common contract.

Every payment method must implement `pay()` and return a boolean indicating success or failure.

## **8. Step 2 – Implement different payment methods**

```

class CreditCard implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(
      `Credit Card payment successful: ₹${amount}`
    );

    return true;
  }
}

class UPI implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(
      `UPI payment successful: ₹${amount}`
    );

    return true;
  }
}

class NetBanking implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(
      `Net Banking payment successful: ₹${amount}`
    );

    return true;
  }
}

```

Each class provides its own implementation of `pay()`.

## **9. Step 3 – Create PaymentService using composition**

```

class PaymentService {
  constructor(
    private paymentMethod: PaymentMethod
  ) {}

  processPayment(amount: number): boolean {
    if (amount <= 0) {
      throw new Error("Invalid payment amount");
    }

    console.log("Starting payment...");

    const result = this.paymentMethod.pay(amount);

    if (result) {
      console.log("Order payment completed");
    } else {
      console.log("Payment failed");
    }

    return result;
  }
}

```

Notice that `PaymentService` depends on the interface `PaymentMethod`, not a particular payment class.

This is an important design decision.

## **10. Step 4 – Execute the payment system**

```

const creditCardPayment = new PaymentService(
  new CreditCard()
);

creditCardPayment.processPayment(2000);

console.log("----------------");

const upiPayment = new PaymentService(
  new UPI()
);

upiPayment.processPayment(1500);

console.log("----------------");

const netBankingPayment = new PaymentService(
  new NetBanking()
);

netBankingPayment.processPayment(3000);

```

**Expected output:**

```
Starting payment...
Credit Card payment successful: ₹2000
Order payment completed
----------------
Starting payment...
UPI payment successful: ₹1500
Order payment completed
----------------
Starting payment...
Net Banking payment successful: ₹3000
Order payment completed
```

## **11. Understand the complete design**

## **Payment system architecture**

**PaymentService**

Calls processPayment(amount)

Depends on the contract

**PaymentMethod interface**

pay(amount): boolean

Different implementations

**CreditCard**

**UPI**

**NetBanking**

### **Which OOP concepts did we use?**

| Concept       | Where we used it                                       |
| ------------- | ------------------------------------------------------ |
| Encapsulation | `PaymentService` keeps its payment method private      |
| Abstraction   | `PaymentMethod` interface                              |
| Polymorphism  | Different classes implement `pay()` differently        |
| Composition   | `PaymentService` contains a `PaymentMethod` dependency |

**Important interview point:** These concepts often work together. A good design doesn't necessarily use only one OOP concept at a time.

# **Part 3 – Real-world SDET application**

## **12. How will you test this payment system?**

As an SDET, your responsibility is to verify that all payment methods behave correctly.

| Test scenario                         | Expected result                           |
| ------------------------------------- | ----------------------------------------- |
| Credit Card payment with valid amount | Payment successful                        |
| UPI payment with valid amount         | Payment successful                        |
| Net Banking payment with valid amount | Payment successful                        |
| Payment with zero amount              | Validation error                          |
| Payment with negative amount          | Validation error                          |
| Payment provider returns failure      | Payment failed                            |
| New Wallet payment introduced         | Existing payment methods continue working |

### **Example: Unit test using a mock payment method**

You can test `PaymentService` independently without connecting to a real payment provider.

```

class MockPayment implements PaymentMethod {
  pay(amount: number): boolean {
    return amount > 0;
  }
}

const mockPayment = new MockPayment();
const paymentService = new PaymentService(mockPayment);

console.log(paymentService.processPayment(1000));
// true

console.log(paymentService.processPayment(0));
// Throws Invalid payment amount

```

This is useful because:

- You don't need a real bank or payment gateway.
- Tests execute faster.
- You can simulate successful and failed payments.
- You can test business logic independently.

### **Where does this fit into Playwright?**

In a Playwright framework, you might use:

```
tests/
  payment.spec.ts

services/
  payment.service.ts

interfaces/
  payment-method.interface.ts

test-data/
  payment.data.ts

mocks/
  payment.mock.ts
```

Your Playwright tests can validate the user journey through the UI, while unit tests validate the payment service's business logic. API tests can independently verify the payment endpoints.

# **Part 4 – Coding assignments with solutions**

## **Assignment 1: Implement Wallet Payment**

**Question:** Add a new payment method called `Wallet` to the existing payment system.

**Solution:**

```

class Wallet implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(`Wallet payment successful: ₹${amount}`);
    return true;
  }
}

const walletPayment = new PaymentService(
  new Wallet()
);

walletPayment.processPayment(500);

```

**Expected output:**

```
Starting payment...
Wallet payment successful: ₹500
Order payment completed
```

Notice that we did not modify `PaymentService`.

This is one benefit of programming against an abstraction.

## **Assignment 2: Implement failed payment**

**Question:** Create a payment class that returns `false` to simulate payment failure.

**Solution:**

```

class FailedPayment implements PaymentMethod {
  pay(amount: number): boolean {
    console.log("Payment gateway declined the transaction");
    return false;
  }
}

const failedPayment = new PaymentService(
  new FailedPayment()
);

failedPayment.processPayment(1000);

```

**Expected output:**

```
Starting payment...
Payment gateway declined the transaction
Payment failed
```

## **Assignment 3: Add encapsulation to a shopping cart**

**Question:** Create a cart that prevents direct modification of its total amount.

**Solution:**

```

class ShoppingCart {
  private totalAmount: number = 0;

  addItem(price: number): void {
    if (price <= 0) {
      throw new Error("Invalid product price");
    }

    this.totalAmount += price;
  }

  getTotal(): number {
    return this.totalAmount;
  }
}

const cart = new ShoppingCart();

cart.addItem(1000);
cart.addItem(500);

console.log(cart.getTotal()); // 1500

```

## **Assignment 4: Use composition for order management**

**Question:** Create an `OrderService` that uses a `PaymentService` to process an order payment.

**Solution:**

```

class OrderService {
  constructor(
    private paymentService: PaymentService
  ) {}

  placeOrder(amount: number): void {
    const paymentSuccess =
      this.paymentService.processPayment(amount);

    if (paymentSuccess) {
      console.log("Order placed successfully");
    } else {
      console.log("Order placement failed");
    }
  }
}

const paymentService = new PaymentService(new UPI());

const orderService = new OrderService(paymentService);

orderService.placeOrder(2500);

```

**Expected output:**

```
Starting payment...
UPI payment successful: ₹2500
Order payment completed
Order placed successfully
```

# **Part 5 – Interview questions and answers**

## **Q1. What is encapsulation?**

Encapsulation is an OOP concept that combines data and methods inside a class and restricts direct access to internal data. In TypeScript, we can use `private`, `protected` and public methods to control access.

**Example:** A bank account uses a private balance and exposes deposit and withdrawal methods.

## **Q2. What is abstraction?**

Abstraction hides internal implementation details and exposes only essential functionality. In TypeScript, we can achieve abstraction using interfaces and abstract classes.

**Example:** A payment interface defines a `pay()` method without exposing the internal payment-processing implementation.

## **Q3. What is polymorphism?**

Polymorphism allows different classes to provide different implementations of the same method or contract.

**Example:** Credit Card, UPI and Net Banking all implement `pay()`, but each processes payments differently.

## **Q4. What is composition?**

Composition is a design approach in which a class uses objects of other classes to build its functionality.

**Example:** `OrderService` uses `PaymentService` to process payments.

## **Q5. Difference between abstraction and encapsulation?**

| Abstraction                          | Encapsulation                     |
| ------------------------------------ | --------------------------------- |
| Hides implementation details         | Protects internal data            |
| Focuses on what an object does       | Focuses on controlling access     |
| Uses interfaces and abstract classes | Uses access modifiers and methods |
| Example: Payment interface           | Example: Private bank balance     |

## **Q6. Difference between inheritance and composition?**

Inheritance represents an "is-a" relationship, while composition represents a "has-a" relationship.

For example, `Admin` is a `User`, whereas `OrderService` has a `PaymentService`.

## **Q7. Why is composition often preferred over inheritance?**

Composition provides flexibility by allowing classes to use independent components. It reduces tight coupling and avoids unnecessarily deep inheritance hierarchies.

## **Q8. How does polymorphism help automation frameworks?**

It allows a framework to work with different implementations through a common interface. For example, multiple API clients or payment providers can follow the same contract while implementing different behavior.

# **Part 6 – Quick revision notes**

| Concept       | Simple definition                 | Example                         |
| ------------- | --------------------------------- | ------------------------------- |
| Encapsulation | Protect internal data             | Private bank balance            |
| Abstraction   | Hide implementation details       | Payment interface               |
| Polymorphism  | Same contract, different behavior | Credit Card and UPI             |
| Composition   | Combine independent objects       | OrderService has PaymentService |
| Inheritance   | Child class extends parent        | Admin extends User              |

### **Remember these four interview lines**

1. **Encapsulation:** Protect data by controlling access.
2. **Abstraction:** Show what an object does, hide how it works.
3. **Polymorphism:** Same method contract, different implementations.
4. **Composition:** Build functionality by combining reusable objects.

# **Part 7 – Knowledge assessment**

Try these questions to check your understanding.

**Week 5 Day 4 Quiz**

0/5 answered

**1. Which OOP concept protects the internal data of a class?**

Abstraction

Encapsulation

Polymorphism

Composition

**2. Which concept allows Credit Card and UPI to implement the same pay() method differently?**

Inheritance

Encapsulation

Polymorphism

Composition

**3. A class uses Logger and EmailService objects. Which concept is this?**

Composition

Inheritance

Abstraction

Overloading

**4. Which TypeScript feature can define a common contract for payment methods?**

Interface

Constructor only

Private field

Enum only

**5. Admin extends User. Which relationship does this represent?**

Has-a

Is-a

Uses-a

Part-of

Submit answers

## **Week 5 Day 4 – Completion checklist**

- Understand encapsulation and abstraction.
- Understand polymorphism and composition.
- Explain inheritance vs composition.
- Build the payment system using TypeScript.
- Add Wallet and Failed Payment implementations.
- Understand how these concepts apply to SDET frameworks.
- Complete the knowledge assessment.

## **Next lesson – Week 5 Day 5**

**Generics, Generic Constraints and Utility Types**

We will cover:

1. What are generics and why do we need them?
2. Generic functions and classes.
3. Generic constraints using `extends`.
4. TypeScript utility types:
   - `Partial`
   - `Required`
   - `Pick`
   - `Omit`
   - `Readonly`
5. Build a reusable generic API response type.
6. Apply generics to API automation and Playwright framework design.
