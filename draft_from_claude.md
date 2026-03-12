# ByteBites UML Class Diagram

Based on the `bytebites_spec.md` specification, here's a UML-style class diagram for the four classes using Mermaid:

```mermaid
classDiagram
    class Customer {
        - name: String
        - purchaseHistory: List~Transaction~
        + getName() String
        + addPurchase(transaction: Transaction) void
        + getPurchaseHistory() List~Transaction~
    }

    class FoodItem {
        - name: String
        - price: double
        - category: String
        - popularityRating: double
        + getName() String
        + getPrice() double
        + getCategory() String
        + getPopularityRating() double
    }

    class Menu {
        - items: List~FoodItem~
        + addItem(item: FoodItem) void
        + removeItem(item: FoodItem) void
        + filterByCategory(category: String) List~FoodItem~
        + getItems() List~FoodItem~
    }

    class Transaction {
        - items: List~FoodItem~
        - totalCost: double
        + addItem(item: FoodItem) void
        + computeTotalCost() void
        + getTotalCost() double
        + getItems() List~FoodItem~
    }

    Customer "1" --> "*" Transaction : makes
    Transaction "*" --> "*" FoodItem : contains
    Menu "1" --> "*" FoodItem : contains
```

## Key Relationships

- **Customer** → **Transaction**: 1-to-many (one customer can have multiple transactions)
- **Transaction** → **FoodItem**: 1-to-many (one transaction contains multiple food items)
- **Menu** → **FoodItem**: 1-to-many (menu holds all available food items)
