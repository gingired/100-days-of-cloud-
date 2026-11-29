# Day 42: Building and Managing NoSQL Databases with AWS DynamoDB

## Overview

In this lab, I provisioned and managed an Amazon DynamoDB NoSQL table (`nautilus-tasks`) to store task records for the Nautilus DevOps team's To-Do application. By defining a string partition key (`taskId`), inserting structured task items with `description` and `status` attributes, and verifying item states through **Explore items**, I confirmed that tasks are stored and tracked reliably with appropriate progress values (`completed` and `in-progress`).

---

## Lab Requirements

* **Table Name:** `nautilus-tasks`
* **Primary Key (Partition Key):** `taskId` (`String`)
* **Task 1 Record:** `taskId: '1'`, `description: 'Learn DynamoDB'`, `status: 'completed'`
* **Task 2 Record:** `taskId: '2'`, `description: 'Build To-Do App'`, `status: 'in-progress'`
* **Verification Target:** Confirm `nautilus-tasks` reaches `Active` status and both task records reflect their expected `status` values.

---

## Step-by-Step Implementation

### Step 1: Create the DynamoDB Table (`nautilus-tasks`)

* Navigated to the **Amazon DynamoDB** dashboard in the AWS Management Console and clicked **Create table**.
* Entered **`nautilus-tasks`** as the table name.
* Configured **`taskId`** as the partition key with data type **String**.
* Clicked **Create table** and waited for the table status to transition from **Creating** to **`Active`**.

### Step 2: Insert Task 1 Item

* Selected the **`nautilus-tasks`** table and chose **Action $\rightarrow$ Create items** (or **Explore table items $\rightarrow$ Create item**).
* Entered **`1`** (String) for `taskId`.
* Added string attribute **`description`** with value **`Learn DynamoDB`**.
* Added string attribute **`status`** with value **`completed`**, then saved the item.

### Step 3: Insert Task 2 Item

* Opened the item creation form again to insert the second task record.
* Entered **`2`** (String) for `taskId`.
* Added string attribute **`description`** with value **`Build To-Do App`**.
* Added string attribute **`status`** with value **`in-progress`**, then saved the item.

### Step 4: Inspect and Verify Records via Explore Items

* Selected **Explore items** from the DynamoDB navigation pane (or opened **Explore table items** on `nautilus-tasks`).
* Reviewed the returned item list to verify that `taskId: '1'` has `description: 'Learn DynamoDB'` and `status: 'completed'`, and `taskId: '2'` has `description: 'Build To-Do App'` and `status: 'in-progress'`.

---

## Verification & Results

* Confirmed **`nautilus-tasks`** was provisioned cleanly and reached the **`Active`** state.
* Verified that both Task 1 (`'completed'`) and Task 2 (`'in-progress'`) were persisted with their exact `taskId`, `description`, and `status` attributes in **Explore items**.

---

## Key Takeaways

* **Schema Flexibility in NoSQL:** DynamoDB only requires defining the primary key (`taskId`) up front at table creation, allowing attributes like `description` and `status` to be added flexibly per item.
* **Unique Item Identification:** Using a distinct `taskId` (`'1'` and `'2'`) as the partition key ensures each task item is uniquely addressed and easily retrieved or updated as task progress changes.
