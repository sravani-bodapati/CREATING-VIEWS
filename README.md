# CREATING-VIEWS

# Creating Views – School Database Example

## Overview

This project demonstrates how to **create and use views** in SQL.
A **view** is a virtual table based on the result of a query, which can simplify complex joins and improve query readability.

The example uses a school database (**SCHOOLDB**) containing:

* **CLASSES** – information about classes and their teachers.
* **STUDENTS** – information about students, their class, and age.

##  Tables & Sample Data

### 1. CLASSES Table

| CLASS\_ID | CLASS\_NAME | TEACHER\_NAME |
| --------- | ----------- | ------------- |
| 101       | MATHS       | RANI MADAM    |
| 102       | PHYSICS     | KANCHANA      |

### 2. STUDENTS Table

| STUDENT\_ID | STUDENT\_NAME | CLASS\_ID | AGE |
| ----------- | ------------- | --------- | --- |
| 1           | SRAVANI       | 101       | 19  |
| 2           | MAHITHA       | 102       | 20  |
| 3           | PRIYA         | 102       | 19  |


## View Created

**STUDENTCLASSINFO** – Combines student and class details:

| STUDENT\_NAME | CLASS\_NAME | TEACHER\_NAME |
| ------------- | ----------- | ------------- |
| SRAVANI       | MATHS       | RANI MADAM    |
| MAHITHA       | PHYSICS     | KANCHANA      |
| PRIYA         | PHYSICS     | KANCHANA      |

## Example Queries Using the View

1. **Find Students in 'MATHS'**

   * Result: SRAVANI

2. **Count Students per Class**

   * MATHS → 1
   * PHYSICS → 2

3. **Teachers with More Than 1 Student**

   * KANCHANA → 2 students
