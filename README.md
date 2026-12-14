PE/2022/011
A.M.H.S Attanayake

# Personal Expense Tracker

## Project Description

The Personal Expense Tracker is a mobile application developed using React Native and Expo. It allows users to manage their daily expenses efficiently by adding, viewing, updating, deleting, searching, and filtering expense records.

The application uses a local SQLite database to store expense information permanently on the device.

## Features

- **Add Expenses:** Add new expenses with a title, amount, and category.
- **View Expenses:** Display all saved expense records.
- **Update Expenses:** Edit existing expenses by selecting an expense card.
- **Delete Expenses:** Remove unwanted expense records.
- **Search Expenses:** Search expenses by title.
- **Category Filtering:** Filter expenses by Food, Transport, Bills, and Other categories.
- **Total Calculation:** Calculate the total expenses using the SQL SUM() function.
- **Data Validation:** Validate user inputs before saving expense records.
- **Local Storage:** Store expense data using SQLite.

## Technologies Used

- React Native
- Expo
- TypeScript
- SQLite (expo-sqlite)
- JavaScript / SQL

## Database Structure

The application uses a SQLite database with an `expenses` table.

| Column | Data Type | Description |
|---|---|---|
| id | INTEGER | Unique expense ID |
| title | TEXT | Expense title |
| amount | REAL | Expense amount |
| category | TEXT | Expense category |
| date | TEXT | Expense date |

## Expense Categories

- Food
- Transport
- Bills
- Other

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd PersonalExpenseTracker
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Install Expo SQLite:

   ```bash
   npx expo install expo-sqlite
   ```

5. Start the application:

   ```bash
   npx expo start
   ```

6. Run the application using Expo Go or an emulator.

## Project Structure

```text
PersonalExpenseTracker/
│
├── app/
│   ├── _layout.tsx
│   └── index.tsx
│
├── db/
│   └── database.ts
│
├── Output_Screens/
│
├── assets/
│
├── package.json
└── README.md
```

## Application Screenshots

The `Output_Screens` folder contains screenshots demonstrating the application functionality, including:

- Initial Expense Tracker Screen
- Adding an Expense
- Adding Multiple Expenses
- Searching Expenses
- Filtering Expenses by Category
- Updating an Expense

## Learning Outcomes

Through this practical session, I learned how to:

- Initialize and manage a local SQLite database using SQLiteProvider.
- Create relational database tables.
- Execute SQL queries using expo-sqlite.
- Perform CRUD operations.
- Use SQL aggregate functions such as SUM().
- Implement searching and category-based filtering.
- Connect SQLite database operations with React Native UI components.
