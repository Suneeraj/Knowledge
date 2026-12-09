# L02: AWS Lambda -- Sort Numbers, IAM Execution Role and CloudWatch Logs

**Duration:** 45--60 minutes\
**Level:** Beginner\
**Prerequisites:** AWS account, access to the AWS Management Console,
and completion of the previous Lambda addition exercise.

## Learning objectives

By the end of this lab, you will be able to:

1.  Create a Python Lambda function that sorts a list of numbers.
2.  Create a customer-managed IAM policy for CloudWatch Logs.
3.  Create a separate IAM execution role and attach the policy.
4.  Attach the execution role to the Lambda function.
5.  Create and run a Lambda test event.
6.  View the function's input and output in CloudWatch Logs.
7.  Run a basic query in CloudWatch Logs Insights.

## Free Tier and cost guidance

-   This exercise uses Lambda, IAM, and CloudWatch Logs only.
-   Do not create EC2 instances, S3 buckets, NAT Gateways, databases, or
    paid directory services.
-   Lambda and CloudWatch Logs have usage allowances, but they are not
    unlimited. Charges may apply if the account exceeds its applicable
    free usage allowance.
-   Keep test events small and invoke the function only a few times.
-   Set a short retention period for the log group and delete the lab
    resources when finished.
-   Check the current pricing and Free Tier terms for your AWS account
    and Region before starting.

AWS references: - Lambda execution role and logging permissions:
https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html -
Lambda logs in CloudWatch:
https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html -
CloudWatch pricing: https://aws.amazon.com/cloudwatch/pricing/ - Lambda
pricing: https://aws.amazon.com/lambda/pricing/

------------------------------------------------------------------------

## 1. Create the IAM policy for CloudWatch Logs

The Lambda function needs permission to create a log group, create log
streams, and write log events to CloudWatch Logs.

### 1.1 Open IAM

1.  Sign in to the AWS Management Console.
2.  Search for **IAM**.
3.  Open **IAM**.
4.  In the navigation pane, select **Policies**.
5.  Select **Create policy**.
6.  Select the **JSON** tab.
7.  Remove the sample policy.
8.  Copy and paste the following JSON.

### 1.2 IAM policy JSON

Policy name: `SortNumbersLambdaLogsPolicy`

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCreateLogGroup",
      "Effect": "Allow",
      "Action": "logs:CreateLogGroup",
      "Resource": "*"
    },
    {
      "Sid": "AllowWriteToSortNumbersLogGroup",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:REGION:ACCOUNT_ID:log-group:/aws/lambda/sortNumbers:*"
    }
  ]
}
```

**Update the policy before creating it:**

1.  Replace `REGION` with your AWS Region, for example `ap-south-1`.
2.  Replace `ACCOUNT_ID` with your 12-digit AWS Account ID.
3.  Keep the trailing `:*` wildcard in the log group ARN. It covers the
    log streams inside that log group.
4.  Select **Next**.
5.  Enter the policy name `SortNumbersLambdaLogsPolicy`.
6.  Review the policy.
7.  Select **Create policy**.

**What do these permissions mean?**

  Permission               Purpose
  ------------------------ --------------------------------------
  `logs:CreateLogGroup`    Allows the log group to be created
  `logs:CreateLogStream`   Allows Lambda to create a log stream
  `logs:PutLogEvents`      Allows Lambda to write log messages

The first statement uses `Resource: "*"` because the log group may not
exist when Lambda first runs. The second statement restricts log-stream
creation and log writing to the `sortNumbers` log group.

------------------------------------------------------------------------

## 2. Create the IAM execution role

An execution role is the IAM role that Lambda assumes when the function
runs. The role supplies the permissions the function needs.

### 2.1 Create the role

1.  In the IAM navigation pane, select **Roles**.
2.  Select **Create role**.
3.  Under **Trusted entity type**, select **AWS service**.
4.  Under **Use case**, select **Lambda**.
5.  Select **Next**.
6.  On the permissions page, search for `SortNumbersLambdaLogsPolicy`.
7.  Select the checkbox beside the policy.
8.  Select **Next**.
9.  Enter the role name: `SortNumbersLambdaExecutionRole`.
10. Review the trusted entity and permissions.
11. Select **Create role**.

### 2.2 Verify the role

1.  Open **IAM → Roles**.
2.  Search for `SortNumbersLambdaExecutionRole`.
3.  Open the role.
4.  Under **Permissions**, confirm that `SortNumbersLambdaLogsPolicy` is
    attached.
5.  Open the **Trust relationships** tab.
6.  Confirm that the trusted service principal is
    `lambda.amazonaws.com`.

The trust relationship allows the Lambda service to assume this role.
The permissions policy allows the function to write to its CloudWatch
log group.

### 2.3 Example trust policy

AWS creates the trust relationship when you choose **AWS service →
Lambda**. It should be similar to this:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

You normally do not need to paste this manually when you create the role
using the Lambda use case.

------------------------------------------------------------------------

## 3. Create the sorting Lambda function

### 3.1 Create the function

1.  Search for **Lambda** in the AWS Console.
2.  Open **Lambda**.
3.  Select **Create function**.
4.  Choose **Author from scratch**.
5.  Enter the function name: `sortNumbers`.
6.  Select a supported Python runtime, for example **Python 3.12** if
    available in your Region.
7.  Under **Permissions**, expand **Change default execution role**.
8.  Select **Use an existing role**.
9.  Choose `SortNumbersLambdaExecutionRole`.
10. Select **Create function**.

### 3.2 Add the Python code

1.  Open the `sortNumbers` function.
2.  Open the **Code** tab.
3.  Open the `lambda_function.py` file.
4.  Replace the existing code with the following:

``` python
import json

def lambda_handler(event, context):
    # Read the list of numbers from the input event
    numbers = event.get("numbers", [])

    # Log the input
    print(json.dumps({
        "type": "SORT_INPUT",
        "numbers": numbers
    }))

    # Validate the input
    if not isinstance(numbers, list):
        raise ValueError("'numbers' must be a list")

    if not all(isinstance(n, (int, float)) and not isinstance(n, bool)
               for n in numbers):
        raise ValueError("All items in 'numbers' must be numbers")

    # Sort the numbers in ascending order
    sorted_numbers = sorted(numbers)

    # Prepare the output
    result = {
        "original_numbers": numbers,
        "sorted_numbers": sorted_numbers
    }

    # Log the output
    print(json.dumps({
        "type": "SORT_OUTPUT",
        "result": result
    }))

    return result
```

5.  Select **Deploy**.
6.  Wait for the successful deployment message.

**What does the code do?**

-   `event.get("numbers", [])` reads the input list from the test event.
-   `sorted(numbers)` sorts the values in ascending order.
-   `print()` writes messages to the Lambda execution logs.
-   `return result` sends the result back to the Lambda caller.

------------------------------------------------------------------------

## 4. Create a Lambda test event

1.  Open the `sortNumbers` Lambda function.
2.  Select the **Test** tab.
3.  Select **Create new event**.
4.  Enter the event name: `SortNumbersTest`.
5.  Choose the JSON event editor.
6.  Replace the sample event with:

``` json
{
  "numbers": [9, 1, 5, 3, 8, 2]
}
```

7.  Select **Save**.
8.  Select **Test**.

### Expected output

``` json
{
  "original_numbers": [9, 1, 5, 3, 8, 2],
  "sorted_numbers": [1, 2, 3, 5, 8, 9]
}
```

**Expected result:** The Lambda function executes successfully and
returns the numbers in ascending order.

### Try another test event

Create another test event named `SortDescendingInputTest`:

``` json
{
  "numbers": [45, 12, 90, 3, 27]
}
```

Expected sorted output:

``` json
[3, 12, 27, 45, 90]
```

The function sorts in ascending order regardless of the order of the
input numbers.

------------------------------------------------------------------------

## 5. View the Lambda log group in CloudWatch

Lambda sends messages written by `print()` to CloudWatch Logs when its
execution role has the required permissions.

1.  Search for **CloudWatch** in the AWS Console.
2.  Open **CloudWatch**.
3.  In the navigation pane, select **Logs → Log groups**.
4.  Search for the log group: `/aws/lambda/sortNumbers`.
5.  Open the log group.
6.  Open the latest log stream.
7.  Review the log events.

You should find messages similar to these:

``` text
{"type": "SORT_INPUT", "numbers": [9, 1, 5, 3, 8, 2]}
{"type": "SORT_OUTPUT", "result": {"original_numbers": [9, 1, 5, 3, 8, 2], "sorted_numbers": [1, 2, 3, 5, 8, 9]}}
```

You may also see Lambda platform messages such as `START`, `END`, and
`REPORT`.

**Important:** It can take a few minutes for log events to appear.
Invoke the function at least once if the log group has not yet been
created.

------------------------------------------------------------------------

## 6. Practise CloudWatch Logs Insights

CloudWatch Logs Insights lets you search and analyse log events.

### 6.1 Open Logs Insights

1.  Open **CloudWatch**.
2.  In the navigation pane, select **Logs → Logs Insights**.
3.  In the log-group selector, select `/aws/lambda/sortNumbers`.
4.  Choose a time range that includes your recent Lambda test.
5.  Enter the following query:

``` sql
fields @timestamp, @message
| filter @message like /SORT_INPUT/
| sort @timestamp desc
| limit 20
```

6.  Select **Run query**.

**Expected result:** You should see the input numbers received by the
Lambda function.

### 6.2 Query the sorted output

Replace the query with:

``` sql
fields @timestamp, @message
| filter @message like /SORT_OUTPUT/
| sort @timestamp desc
| limit 20
```

Select **Run query**.

**Expected result:** You should see the sorted numbers returned by the
function.

### 6.3 Query both input and output

Try this query:

``` sql
fields @timestamp, @message
| filter @message like /SORT_INPUT|SORT_OUTPUT/
| sort @timestamp desc
| limit 50
```

**Expected result:** Both input and output log messages appear in the
results.

### 6.4 Understand the query

  Query command   Meaning
  --------------- --------------------------------------
  `fields`        Selects the fields to display
  `@timestamp`    Time when the log event was recorded
  `@message`      Log message content
  `filter`        Filters matching log events
  `like`          Searches for a matching pattern
  `sort`          Sorts the query results
  `desc`          Shows newest events first
  `limit`         Limits the number of returned events

------------------------------------------------------------------------

## 7. Troubleshooting

### Lambda executes successfully, but no logs appear

1.  Open **IAM → Roles**.
2.  Select `SortNumbersLambdaExecutionRole`.
3.  Confirm that `SortNumbersLambdaLogsPolicy` is attached.
4.  Check that the policy's Region and Account ID match the Lambda
    function's Region and account.
5.  Check that the log group resource matches `/aws/lambda/sortNumbers`.
6.  Open the Lambda function and select **Configuration → Permissions**.
7.  Confirm that the execution role is `SortNumbersLambdaExecutionRole`.
8.  Run the Lambda test again.
9.  Wait a few minutes and refresh the CloudWatch log group.

### Access denied error

Check the following:

-   The role trust policy contains the service principal
    `lambda.amazonaws.com`.
-   The custom policy allows `logs:CreateLogGroup`,
    `logs:CreateLogStream`, and `logs:PutLogEvents`.
-   The log group ARN in the policy uses the correct Region and Account
    ID.
-   No permissions boundary, service control policy, or explicit deny is
    blocking the action.

### Lambda returns an error

Check the test event. The event must contain a JSON array named
`numbers`, for example:

``` json
{
  "numbers": [4, 2, 7, 1]
}
```

The function accepts numbers only. Text values such as `"four"` will
cause a validation error.

------------------------------------------------------------------------

## 8. Completion checklist

-   [ ] I created the custom IAM policy `SortNumbersLambdaLogsPolicy`.
-   [ ] I created the IAM role `SortNumbersLambdaExecutionRole`.
-   [ ] I verified that the role trusts `lambda.amazonaws.com`.
-   [ ] I attached the custom policy to the role.
-   [ ] I created the `sortNumbers` Lambda function.
-   [ ] I attached the custom execution role to the Lambda function.
-   [ ] I deployed the Python sorting code.
-   [ ] I created and ran a Lambda test event.
-   [ ] I verified that the output is sorted in ascending order.
-   [ ] I found the `/aws/lambda/sortNumbers` log group.
-   [ ] I viewed the input and output log messages.
-   [ ] I ran a Logs Insights query to find input events.
-   [ ] I ran a Logs Insights query to find output events.

## 9. Key takeaways

-   Lambda runs code without requiring you to manage servers.
-   The `event` parameter contains the input sent to the function.
-   The Lambda execution role defines what AWS services the function can
    access.
-   The role trust policy allows the Lambda service to assume the role.
-   The permissions policy allows the function to write to CloudWatch
    Logs.
-   Python `print()` statements are sent to CloudWatch Logs when the
    role has the required permissions.
-   CloudWatch Logs stores the log events.
-   CloudWatch Logs Insights searches and analyses those events.

## 10. Cleanup – Delete everything created in this lab

**Important:** Complete cleanup only after the trainer confirms that everyone has finished the exercise. These steps delete the Lambda function, its CloudWatch log group, the IAM execution role, and the custom IAM policy created for this lab.

### 10.1 Delete the Lambda function

1. Open **Lambda → Functions**.
2. Select `sortNumbers`.
3. Choose **Actions → Delete**.
4. Enter the confirmation text if requested.
5. Confirm deletion.

**Verify:** `sortNumbers` no longer appears in the Lambda functions list.

### 10.2 Delete the CloudWatch log group

1. Open **CloudWatch → Logs → Log groups**.
2. Search for `/aws/lambda/sortNumbers`.
3. Select that log group.
4. Choose **Delete**.
5. Confirm deletion.

**Important:** Deleting the log group permanently deletes the log streams and log events stored in it. Make sure you do not need the logs for review or evidence before deleting them.

**Verify:** `/aws/lambda/sortNumbers` no longer appears in the log groups list.

### 10.3 Delete the IAM execution role

1. Open **IAM → Roles**.
2. Search for `SortNumbersLambdaExecutionRole`.
3. Select the role.
4. Choose **Delete**.
5. Confirm the role name if prompted.
6. Complete deletion.

**Verify:** `SortNumbersLambdaExecutionRole` no longer appears in the roles list.

### 10.4 Delete the custom IAM policy

1. Open **IAM → Policies**.
2. Search for `SortNumbersLambdaLogsPolicy`.
3. Select the policy.
4. Choose **Delete**.
5. Confirm deletion.

If AWS says the policy is still attached, check **Attached entities**, detach it from any remaining roles, and retry deletion. Do not detach it from resources belonging to another lab or application.

**Verify:** `SortNumbersLambdaLogsPolicy` no longer appears in the customer-managed policies list.

### 10.5 Final cleanup verification

Confirm that all four resources created for this exercise have been deleted:

| Resource | Name | Expected state |
|---|---|---|
| Lambda function | `sortNumbers` | Deleted |
| CloudWatch log group | `/aws/lambda/sortNumbers` | Deleted |
| IAM role | `SortNumbersLambdaExecutionRole` | Deleted |
| Customer-managed IAM policy | `SortNumbersLambdaLogsPolicy` | Deleted |

**Do not delete:**

- The IAM users or groups from the previous IAM lab.
- The `sumTwoNumbers` Lambda function from the previous exercise.
- Any IAM role, policy, Lambda function, or CloudWatch log group used by another lab or application.
- Any shared training or account resources.

**Lab completed:** You have created and tested a sorting Lambda, configured a dedicated execution role and custom logging policy, inspected input and output using CloudWatch Logs Insights, and deleted all resources created specifically for this lab.
