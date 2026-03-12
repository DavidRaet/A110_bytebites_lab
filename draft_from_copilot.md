# ByteBites — UML Class Diagram (Draft)

```mermaid
classDiagram
    class Customer {
        +String name
        +List~Transaction~ purchase_history
    }

    class FoodItem {
        +String name
        +float price
        +String category
        +float popularity_rating
    }

    class Items {
        +List~FoodItem~ food_items
        +add_item(item: FoodItem) void
        +filter_by_category(category: String) List~FoodItem~
    }

    class Transaction {
        +List~FoodItem~ selected_items
        +compute_total() float
    }

    Customer "1" --> "*" Transaction : has purchase history
    Transaction "*" --> "*" FoodItem : contains
    Items "1" --> "*" FoodItem : manages
```
