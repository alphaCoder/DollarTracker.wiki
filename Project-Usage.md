# Business Functionality

DollarTracker currently supports two types of Expense Report commonly called as **ExpenseStory**.

* Individual
* Shared (2 or more people)

Each **ExpenseStory** has the following fields

* Income
* Budget
* Start Date
* End Date

For a **Shared ExpenseStory** more that one person add **Expense** at a time.

Each **ExpenseStory** can have 0 or more **Expense** items

Each **Expense** item is the actual expense you have encountered.

Example:
Buying some groceries in a Grocery store.



``` c# 
     public partial class ExpenseStory
     {
        public string ExpenseStoryId { get; set; }
        public string ExpenseStoryTypeId { get; set; }
        public Nullable<float> Budget { get; set; }
        public Nullable<float> Income { get; set; }
        public System.Guid CreatedBy { get; set; }
        public System.DateTime StartDt { get; set; }
        public System.DateTime EndDt { get; set; }
        public System.DateTime CreatedUtcDt { get; set; }
     }
```

