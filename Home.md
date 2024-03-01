# Efficient Data Transfer and Error Handling for Intraday Trading Analysis

In the context of a brokerage firm managing high volumes of intraday trades, efficient and accurate data transfer from operational databases to analytical platforms is paramount. This guide outlines the development of an anonymous PL/SQL block designed for this purpose, leveraging advanced PL/SQL features for performance and reliability.

## Objective

The goal is to create a PL/SQL block that:
- Transfers aggregated intraday trading data from a `trades_table` to an `analytics_table`.
- Utilizes Cursors, BULK COLLECT, and FORALL for efficient data processing.
- Implements comprehensive exception handling to log and display errors during data insertion.

## Implementation Steps

### 1. Data Aggregation and Retrieval
- **Use of Cursor and BULK COLLECT**: Employ a cursor to select and aggregate necessary data from `trades_table`, focusing on fields like `security_id`. Utilize BULK COLLECT to efficiently fetch this aggregated data into a PL/SQL collection.

### 2. Efficient Data Insertion
- **FORALL for Insertion**: Apply FORALL to insert the aggregated data from the collection into `analytics_table`, ensuring optimal performance during the data transfer process.

### 3. Exception Handling Mechanism
- **Logging and Displaying Errors**: Implement a robust exception handling strategy within the FORALL loop to catch any insertion errors.
  - Log these errors to an `error_log` table, including details like error messages and relevant identifiers.
  - Display the same error messages on the console for real-time monitoring and response.

## Error Handling and Console Display
Incorporate a detailed exception handling block that performs the following:
- Inserts error details into `error_log` upon encountering insertion failures.
- Utilizes DBMS_OUTPUT.PUT_LINE to display error messages on the console, enhancing visibility into potential issues during execution.

## Query Development with Analytic Function

Construct a query that leverages analytic functions to analyze trading data directly from `analytics_table`, aiming to provide insights such as the running total of trade volumes and moving averages of trade prices.

### Example Query

```sql
SELECT security_id,
       date,
       SUM(total_volume) OVER (PARTITION BY security_id ORDER BY date) AS running_total_volume,
       AVG(average_price) OVER (PARTITION BY security_id ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg_price
FROM analytics_table
ORDER BY security_id, date;
