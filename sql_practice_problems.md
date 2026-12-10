# SQL Practice Problems (Basic to Medium)

A set of 30 problems built on one small schema. Set up the tables once, then work through the problems in order. Write your solutions in separate `.sql` files (e.g. `queries/basics/01_all_employees.sql`).

Works with MySQL and PostgreSQL. Minor syntax differences are noted where they matter.

---

## Setup: Schema

```sql
CREATE TABLE departments (
    dept_id     INT PRIMARY KEY,
    dept_name   VARCHAR(50) NOT NULL,
    location    VARCHAR(50)
);

CREATE TABLE employees (
    emp_id      INT PRIMARY KEY,
    first_name  VARCHAR(50),
    last_name   VARCHAR(50),
    dept_id     INT,
    manager_id  INT,
    salary      DECIMAL(10,2),
    hire_date   DATE,
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);

CREATE TABLE customers (
    customer_id    INT PRIMARY KEY,
    customer_name  VARCHAR(100),
    city           VARCHAR(50),
    country        VARCHAR(50),
    signup_date    DATE
);

CREATE TABLE products (
    product_id    INT PRIMARY KEY,
    product_name  VARCHAR(100),
    category      VARCHAR(50),
    price         DECIMAL(10,2)
);

CREATE TABLE orders (
    order_id     INT PRIMARY KEY,
    customer_id  INT,
    order_date   DATE,
    status       VARCHAR(20),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    item_id     INT PRIMARY KEY,
    order_id    INT,
    product_id  INT,
    quantity    INT,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

## Setup: Sample Data

```sql
INSERT INTO departments VALUES
(1, 'Engineering', 'Hyderabad'),
(2, 'Sales',       'Mumbai'),
(3, 'HR',          'Bengaluru'),
(4, 'Marketing',   'Delhi'),
(5, 'Finance',     'Chennai');

INSERT INTO employees VALUES
(1,  'Arjun',  'Rao',     1, NULL, 150000, '2018-03-12'),
(2,  'Priya',  'Sharma',  1, 1,    110000, '2019-07-01'),
(3,  'Rahul',  'Verma',   1, 1,     95000, '2021-01-15'),
(4,  'Sneha',  'Iyer',    2, NULL, 120000, '2017-11-20'),
(5,  'Vikram', 'Singh',   2, 4,     70000, '2020-05-10'),
(6,  'Anita',  'Reddy',   2, 4,     65000, '2022-02-28'),
(7,  'Karan',  'Mehta',   3, NULL,  80000, '2016-09-05'),
(8,  'Divya',  'Nair',    3, 7,     55000, '2023-04-17'),
(9,  'Rohit',  'Gupta',   4, NULL,  90000, '2019-12-03'),
(10, 'Meera',  'Joshi',   4, 9,     60000, '2021-08-22'),
(11, 'Suresh', 'Kumar',   1, 1,     85000, '2022-06-30'),
(12, 'Neha',   'Patel',   NULL, NULL, 50000, '2024-01-10');

INSERT INTO customers VALUES
(1, 'Aarav Textiles',   'Hyderabad', 'India',     '2022-01-15'),
(2, 'Bluebird Traders', 'Mumbai',    'India',     '2022-03-20'),
(3, 'Cedar & Co',       'London',    'UK',        '2022-06-11'),
(4, 'Delta Supplies',   'Dubai',     'UAE',       '2023-02-02'),
(5, 'Evergreen Mart',   'Delhi',     'India',     '2023-05-18'),
(6, 'Fusion Retail',    'New York',  'USA',       '2023-09-09'),
(7, 'Global Gadgets',   'Chennai',   'India',     '2024-01-25'),
(8, 'Harbor Goods',     'Singapore', 'Singapore', '2024-03-30');

INSERT INTO products VALUES
(1, 'Laptop',          'Electronics', 55000),
(2, 'Smartphone',      'Electronics', 30000),
(3, 'Headphones',      'Electronics',  2500),
(4, 'Office Chair',    'Furniture',    8000),
(5, 'Standing Desk',   'Furniture',   18000),
(6, 'Notebook Pack',   'Stationery',    300),
(7, 'Ballpoint Pens',  'Stationery',    150),
(8, 'Monitor',         'Electronics', 14000);

INSERT INTO orders VALUES
(101, 1, '2024-01-05', 'Delivered'),
(102, 2, '2024-01-18', 'Delivered'),
(103, 1, '2024-02-02', 'Cancelled'),
(104, 3, '2024-02-14', 'Delivered'),
(105, 5, '2024-03-01', 'Shipped'),
(106, 2, '2024-03-12', 'Delivered'),
(107, 4, '2024-04-07', 'Pending'),
(108, 1, '2024-04-20', 'Delivered'),
(109, 6, '2024-05-15', 'Shipped'),
(110, 5, '2024-06-03', 'Delivered');

INSERT INTO order_items VALUES
(1,  101, 1, 1),
(2,  101, 3, 2),
(3,  102, 4, 4),
(4,  102, 6, 10),
(5,  103, 2, 1),
(6,  104, 5, 2),
(7,  104, 8, 2),
(8,  105, 7, 50),
(9,  105, 6, 20),
(10, 106, 2, 3),
(11, 106, 3, 5),
(12, 107, 1, 2),
(13, 108, 8, 4),
(14, 109, 4, 1),
(15, 110, 5, 1),
(16, 110, 3, 3);
```

> Note: customers 7 and 8 have no orders, and employee 12 has no department. These are deliberate, to test JOINs and NULL handling.

---

## Section 1: Basics (SELECT, WHERE, ORDER BY, LIMIT)

**1.** Display all columns and rows from the `employees` table.

**2.** Show only the first name, last name, and salary of all employees.

**3.** List all employees who earn more than 80,000.

**4.** List employees from department 1 (Engineering), ordered by salary from highest to lowest.

**5.** Find all customers who are from India.

**6.** Show the 3 most expensive products.

**7.** List products in the `Electronics` category priced between 2,000 and 30,000 (inclusive).

**8.** Find customers whose name starts with the letter `B` or `E`.

**9.** List all orders that are either `Shipped` or `Pending`.

**10.** Find all employees who do not have a department assigned (NULL `dept_id`).

---

## Section 2: Aggregations (COUNT, SUM, AVG, GROUP BY, HAVING)

**11.** How many employees are there in total?

**12.** Find the highest, lowest, and average salary across the company.

**13.** Count the number of employees in each department (show `dept_id` and the count).

**14.** Show the average salary per department, but only for departments with an average above 70,000.

**15.** Count the number of orders in each status (`Delivered`, `Shipped`, etc.).

**16.** Find the total number of products and the average price in each category.

**17.** For each customer, show how many orders they have placed. Only include customers with 2 or more orders.

---

## Section 3: Joins

**18.** Show each employee's full name along with their department name. (Employees without a department should not appear.)

**19.** Repeat problem 18, but include employees without a department too, showing `NULL` for their department name.

**20.** List all customers and the number of orders each has placed, including customers with zero orders.

**21.** Show each order with the customer name and order date, for `Delivered` orders only.

**22.** For every order item, show the order ID, product name, quantity, and line total (`quantity * price`).

**23.** Find customers who have never placed an order.

**24.** Show each employee alongside their manager's name (self join). Employees without a manager should show `NULL`.

---

## Section 4: Subqueries and CTEs

**25.** Find employees who earn more than the company's average salary.

**26.** Find the product(s) with the highest price, without using `LIMIT`.

**27.** Find customers who have placed at least one order for a product in the `Furniture` category.

**28.** Using a CTE, calculate the total revenue per order (sum of `quantity * price`), then list only orders with revenue above 20,000.

---

## Section 5: Medium Challenges

**29.** For each department, find the highest-paid employee (show department name, employee name, salary). Ties may all be shown.

**30.** Calculate total revenue per customer (excluding `Cancelled` orders), and rank customers from highest to lowest spend using a window function (`RANK()` or `DENSE_RANK()`).

---

## Bonus Practice

- **B1.** Show monthly revenue for 2024 (group by month of `order_date`, excluding cancelled orders).
- **B2.** Find the second-highest salary in the company.
- **B3.** For each employee, show their salary and the difference from their department's average salary.
- **B4.** Find the product category that has generated the most revenue.
- **B5.** Create a view called `order_summary` that shows order ID, customer name, status, and total order value.

---

## How to Use This File

1. Run the schema and sample data in your database.
2. Solve each problem in its own `.sql` file, with a comment header describing the problem.
3. Commit as you go, for example: `git commit -m "Solve joins problems 18-24"`.
4. Once you have attempted a problem yourself, compare your approach with alternatives.
