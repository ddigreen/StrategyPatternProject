# Strategy Pattern — Payment System

This project demonstrates the **Strategy Pattern** in Java for handling different payment methods.

## Structure

- `PaymentStrategy` — the **Strategy** interface that defines the `pay()` method.
- Concrete Strategies:
  - `CreditCardPayment` — Payment via credit card.
  - `PayPalPayment` — Payment via PayPal.
  - `BitcoinPayment` — Payment via Bitcoin.
- `PaymentContext` — Context class that uses the strategy to execute payments.
- `StrategyPatternDemo` — Client to demonstrate Strategy Pattern usage.

## How to run

```bash
javac *.java
java StrategyPatternDemo
```
