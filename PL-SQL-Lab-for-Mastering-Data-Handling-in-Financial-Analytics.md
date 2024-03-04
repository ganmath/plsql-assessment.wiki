# PL/SQL Lab for Mastering Data Handling in Financial Analytics

This hands-on lab is designed to reinforce and apply the concepts covered in the guide on mastering data handling in financial analytics using PL/SQL. Through practical exercises, you'll gain experience with PL/SQL's features for efficient data management and analysis in the context of financial data.

## Lab Overview

The lab is structured into four main sections, each focused on a crucial aspect of using PL/SQL for financial analytics:

1. Setting Up Database and Table Definitions
2. Optimizing Data Transfer with PL/SQL
3. Query Development Using Analytic Functions
4. Implementing and Testing Triggers for Automated Data Handling

### Prerequisites

- Access to an Oracle Database (Oracle XE is a free option)
- SQL Developer or any preferred SQL client tool
- Basic knowledge of SQL and PL/SQL

## Section 1: Setting Up Database and Table Definitions

**Objective**: Get familiar with the database environment and set up the necessary tables.

### Tasks

1. **Create Database Tables**: Referencing the table definitions provided in the guide, create the `source_trades`, `analyzed_trades`, and `error_logs` tables in your Oracle database.
2. **Insert Sample Data**: Populate the `source_trades` table with sample trading data.

## Section 2: Optimizing Data Transfer with PL/SQL

**Objective**: Learn to efficiently transfer data using PL/SQL.

### Tasks

1. **Write the PL/SQL Block**: Refer to the provided code snippet to write a PL/SQL block that aggregates data from `source_trades` and inserts it into `analyzed_trades`, utilizing BULK COLLECT and FORALL.
2. **Test Error Handling**: Create a scenario that causes an error (e.g., constraint violation) and ensure your PL/SQL block logs this error to the `error_logs` table.

## Section 3: Query Development Using Analytic Functions

**Objective**: Use analytic functions to analyze trading data.

### Tasks

1. **Running Total and Moving Average**: Write a query to calculate the running total volume and moving average price for each security in `analyzed_trades`. Experiment with different window sizes for the moving average.
2. **Analyze Results**: Execute your query and analyze the output, focusing on volume and price trends.

## Section 4: Implementing and Testing Triggers for Automated Data Handling

**Objective**: Implement a trigger to automate error logging.

### Tasks

1. **Create the Trigger**: Following the provided example, create the `trg_analyzed_trades_error` trigger. This trigger should log insert errors into the `error_logs` table.
2. **Test the Trigger**: Perform test inserts into `analyzed_trades`, including operations expected to fail, and check that errors are logged in `error_logs`.

## Wrap-Up and Review

- **Concept Review**: Reflect on the key concepts practiced in each lab section.
- **Further Experimentation**: Modify the PL/SQL block or queries to explore different scenarios.
- **Learning Reflection**: Consider how these techniques could be applied to real-world financial data analysis tasks.

Completing this lab will solidify your understanding of PL/SQL for financial data handling, from efficient data transfer to the analytical insights gained through analytic functions and the reliability ensured by automated triggers.
