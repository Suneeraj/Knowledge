# LAB 08: Amazon DynamoDB — Beginner Hands-on Tutorial

**Duration:** 45–60 minutes | **Level:** Beginner

## Learning objectives

By the end of this lab, you will be able to:

- Explain what Amazon DynamoDB is.
- Understand tables, items, attributes and primary keys.
- Create a DynamoDB table using the AWS Console.
- Insert, view, query, update and delete items.
- Understand how AWS Lambda can write data to DynamoDB.
- Identify the IAM permissions required for Lambda access.
- Clean up the resources created during the lab.

---

## 1. What is Amazon DynamoDB?

Amazon DynamoDB is a fully managed NoSQL database service provided by AWS. It stores data as **items** in **tables**.

Unlike a relational database such as MySQL, DynamoDB does not require every item to have exactly the same set of attributes. Each item must, however, contain the table's required primary key attributes.

### Important terms

| Term | Meaning |
|---|---|
| Table | A collection of items. |
| Item | A single record stored in a table. |
| Attribute | A field or property belonging to an item. |
| Primary key | Uniquely identifies an item in a table. |
| Partition key | The key DynamoDB uses to distribute and locate items. |
| Sort key | An optional second key used to organize related items. |

### Example

Imagine a table named `NumberSortingResults`:

| requestId (Partition key) | originalNumbers | sortedNumbers | status |
|---|---|---|---|
| REQ001 | `[9, 1, 5]` | `[1, 5, 9]` | COMPLETED |
| REQ002 | `[8, 2, 6]` | `[2, 6, 8]` | COMPLETED |

Here, `requestId` uniquely identifies each item. The other fields are attributes.

---

## 2. Create a DynamoDB table

1. Sign in to the **AWS Management Console**.
2. Search for and open **DynamoDB**.
3. In the navigation pane, select **Tables**.
4. Select **Create table**.
5. Enter the following details:

   | Setting | Value |
   |---|---|
   | Table name | `NumberSortingResults` |
   | Partition key | `requestId` |
   | Partition key type | String |
   | Sort key | Do not add one for this beginner exercise |

6. Use the default table settings unless the trainer specifies otherwise.
7. If available and approved for the training account, select **On-demand** capacity mode.
8. Select **Create table**.
9. Wait until the table status becomes **Active**.

**Cost reminder:** On-demand capacity is convenient for a beginner lab, but it is not unlimited or automatically free. Check current AWS pricing and your account's Free Tier eligibility before creating resources.

---

## 3. Insert an item into the table

1. Open the `NumberSortingResults` table.
2. Select **Explore table items** (console wording may vary).
3. Select **Create item**.
4. Add these attributes:

   | Attribute | Type | Value |
   |---|---|---|
   | `requestId` | String | `REQ001` |
   | `originalNumbers` | List | `[9, 1, 5, 3]` |
   | `sortedNumbers` | List | `[1, 3, 5, 9]` |
   | `status` | String | `COMPLETED` |

5. For each List, add the numbers as Number values in the DynamoDB item editor.
6. Select **Create item**.

You have now stored one sorting result in DynamoDB.

---

## 4. View and retrieve an item

1. Open **Explore table items** for `NumberSortingResults`.
2. Locate the item with `requestId` equal to `REQ001`.
3. Open the item and inspect its attributes.
4. Confirm that the original numbers, sorted numbers and status are present.

### Scan versus Query

- **Scan:** Reads items across the table. It can consume more read capacity as the table grows.
- **Query:** Finds items using the partition key and, if present, conditions on the sort key.

For this table, use a Query with:
- Partition key: `requestId`
- Value: `REQ001`

A Query is generally preferable when you know the key of the item you want to retrieve.

---

## 5. Update an item

1. In **Explore table items**, select the item with `requestId` equal to `REQ001`.
2. Choose **Edit item**.
3. Change the `status` attribute from `COMPLETED` to `REVIEWED`.
4. Save the changes.
5. Reopen the item and verify the updated status.

The primary key identifies the item. For this exercise, update a regular attribute rather than changing the key.

---

## 6. Delete an item

1. In **Explore table items**, select the item with `requestId` equal to `REQ001`.
2. Choose **Delete item**.
3. Confirm the deletion.
4. Verify that the item is no longer present.

If you want to keep the item for the optional Lambda exercise, do not delete it yet. You can perform this step at the end.

---

## 7. Completion checklist

- [ ] Understood tables, items and attributes.
- [ ] Understood partition keys and sort keys.
- [ ] Created the `NumberSortingResults` table.
- [ ] Inserted an item.
- [ ] Viewed and queried an item.
- [ ] Updated an item.
- [ ] Deleted a test item, if no longer needed.
- [ ] Explained how Lambda can write to DynamoDB.
- [ ] Identified the IAM permission required for Lambda access.

---

## 8. Cost awareness

- DynamoDB pricing depends on capacity mode, reads, writes, storage and enabled features.
- Free usage allowances have eligibility rules and limits; they are not unlimited.
- On-demand capacity can be convenient for a small exercise, but requests and storage may still have pricing implications.
- Keep the table small, avoid unnecessary repeated tests, and review current AWS pricing and Billing information.
- Do not enable optional features such as backups, streams or global tables unless the trainer has reviewed their cost and purpose.

---

## 9. Cleanup

Perform cleanup after the trainer confirms that the lab and any required integration testing are complete.

1. If you used the table with Lambda, remove the DynamoDB permissions from the Lambda execution role when they are no longer required.
2. Open **DynamoDB → Tables**.
3. Select `NumberSortingResults`.
4. Confirm that it is the training table and is not used by another exercise or application.
5. Select **Delete**.
6. Review the confirmation details and confirm deletion.
7. If you created a separate Lambda function only for this exercise, delete it after confirming that it is no longer needed.
8. Review AWS Billing and Cost Management for unexpected usage.

**Warning:** Deleting a DynamoDB table permanently deletes its stored items unless another recovery mechanism is configured. Never delete a shared or pre-existing table.

---

**End of Lab 08 — Amazon DynamoDB**
