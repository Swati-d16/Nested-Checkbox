# Nested Checkbox
### 📌 Intended Behavior

<img width="986" height="307" alt="Screenshot 2025-09-01 001106" src="https://github.com/user-attachments/assets/7a4c8199-8d6c-4dc9-b5e2-102e4cec7114" />

1. **Select All Checkbox**
    - When checked: All categories (Fruits, Vegetables) and all individual items should be checked.
    - When unchecked: All should be deselected.
2. **Parent Category Checkbox (e.g., Fruits / Vegetables)**
    - When checked: All child items under that category should be checked.
    - When unchecked: All child items under that category should be unchecked.
3. **Child Checkbox (e.g., Apple, Banana, Carrot, etc.)**
    - When individual items are selected, the parent should automatically reflect the correct state:
        - **All children selected** → Parent should be checked.
        - **Some children selected** → Parent should be in an **indeterminate state**.
        - **No children selected** → Parent should be unchecked.
