# Session 3B: Amazon SNS — Number-Sorting Notifications

**Duration:** 35–45 minutes | **Level:** Beginner

## Learning objectives
- Understand publish/subscribe messaging.
- Create an SNS topic and confirm an email subscription.
- Give the sorting Lambda permission to publish to SNS.
- Update and test the Lambda function so it sends a notification after sorting.
- Verify that the email notification is received.

## 1. What is Amazon SNS?
Amazon Simple Notification Service (SNS) is a managed publish/subscribe messaging service.

A publisher sends a message to an SNS topic. SNS delivers the message to the topic's subscribers using supported delivery protocols.

Key terms:
- **Topic:** A communication channel.
- **Publisher:** Sends a message to a topic.
- **Subscriber:** Receives messages from a topic.
- **Subscription:** Connects an endpoint to a topic.

## 2. Create an SNS topic
1. Open **Amazon SNS** in the AWS Console.
2. Select **Topics → Create topic**.
3. Choose **Standard**.
4. Topic name: `number-sorting-completed`.
5. Keep the default settings for this introductory exercise.
6. Select **Create topic**.
7. Copy the topic ARN. You will need it when configuring Lambda.

## 3. Create and confirm an email subscription
1. Open the `number-sorting-completed` topic.
2. Select **Create subscription**.
3. Protocol: **Email**.
4. Endpoint: enter an email address you control.
5. Select **Create subscription**.
6. Open the confirmation email and follow the confirmation link.
7. Return to SNS and verify that the subscription status is **Confirmed**.

Do not use another person's email address without permission.

## 4. Give the Lambda execution role permission to publish
The `sortNumbers` function uses the IAM role `SortNumbersLambdaExecutionRole`.

1. Open **IAM → Roles**.
2. Open `SortNumbersLambdaExecutionRole`.
3. Choose **Add permissions → Create inline policy** (the wording may vary).
4. Select the JSON policy editor.
5. Replace the sample policy with the following. Replace `<SNS_TOPIC_ARN>` with the ARN copied in Section 2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "<SNS_TOPIC_ARN>"
    }
  ]
}
```

6. Review the policy and save it with the name `AllowPublishToNumberSortingSNS`.
7. Confirm that the policy is attached to `SortNumbersLambdaExecutionRole`.

This policy grants publish access only to the training topic. Do not use `"Resource": "*"` for this exercise.

## 5. Configure the Lambda function
1. Open **Lambda → Functions → sortNumbers**.
2. Open **Configuration → Environment variables**.
3. Add:
   - Key: `SNS_TOPIC_ARN`
   - Value: the ARN of `number-sorting-completed`
4. Save the environment variable.


## 6. Update the Lambda code to publish a notification

We will use the **existing SQS queue** (`number-sorting-requests`) created in the previous lab to send the input to Lambda.

Lambda will receive the sorting request from SQS, sort the numbers and publish a notification to SNS after successful processing.

Replace the Lambda function code with the following:

```python
import json
import os
import boto3

sns = boto3.client("sns")

def lambda_handler(event, context):
    records = event.get("Records", [])

    if not records:
        raise ValueError("No SQS messages found in the event")

    for record in records:
        message_body = json.loads(record["body"])
        numbers = message_body.get("numbers", [])

        if not isinstance(numbers, list):
            raise ValueError("'numbers' must be a list")

        if not all(
            isinstance(number, (int, float)) and not isinstance(number, bool)
            for number in numbers
        ):
            raise ValueError("All items in 'numbers' must be numbers")

        sorted_numbers = sorted(numbers)

        print("Input numbers:", numbers)
        print("Sorted numbers:", sorted_numbers)

        topic_arn = os.environ["SNS_TOPIC_ARN"]

        message = {
            "status": "COMPLETED",
            "original_numbers": numbers,
            "sorted_numbers": sorted_numbers,
            "message": "Number sorting completed successfully"
        }

        sns.publish(
            TopicArn=topic_arn,
            Subject="Number sorting completed",
            Message=json.dumps(message)
        )

    return {
        "statusCode": 200,
        "message": "Sorting completed and SNS notification published"
    }
```

Select **Deploy**.

**Important:**

- The existing SQS event source mapping must remain enabled.
- Lambda receives messages through the SQS event.
- The `SNS_TOPIC_ARN` environment variable must contain the ARN of the `number-sorting-completed` topic.
- The Lambda execution role must have `sns:Publish` permission for that topic.

---

## 7. Test the SQS-to-Lambda-to-SNS integration

We will send the input through the existing SQS queue instead of invoking Lambda directly.

1. Open **Amazon SQS → Queues**.
2. Open the existing queue named `number-sorting-requests`.
3. Select **Send and receive messages**.
4. In the message body, enter:

   ```json
   {
     "numbers": [45, 12, 90, 3, 27]
   }
   ```

5. Select **Send message**.
6. The Lambda event source mapping polls the SQS queue and invokes the `sortNumbers` function.
7. Open **Lambda → Functions → sortNumbers → Monitor → View CloudWatch logs**.
8. Verify that the logs display the input and sorted numbers.
9. Check the confirmed email inbox for the SNS notification. Check the spam folder if it is not visible.
10. Open the email and verify the original and sorted numbers.

**Expected sorted numbers:** `[3, 12, 27, 45, 90]`

### Troubleshooting

- **Access denied error:** Check that the `sns:Publish` policy is attached to the Lambda execution role and references the correct SNS topic ARN.
- **Lambda is not invoked:** Check that the SQS event source mapping is enabled and points to `number-sorting-requests`.
- **Email not received:** Check that the SNS email subscription is confirmed and that the Lambda environment variable contains the correct topic ARN.

**Note:** After successful processing, the SQS event source mapping automatically deletes the message from the queue. If processing fails, the message may become visible again after the visibility timeout and be retried.


## 8. Understand the flow

1. You invoke `sortNumbers` with a list of numbers.
2. Lambda validates and sorts the numbers.
3. Lambda calls `sns:Publish` on `number-sorting-completed`.
4. SNS delivers the notification to the confirmed email subscriber.

This is a completed, standalone SNS integration lab. You do not need to wait for the final project to connect SNS to Lambda.

## 9. SNS versus SQS

| SNS | SQS |
|---|---|
| Pub/sub messaging | Message queue |
| Delivers messages to subscribers | Holds messages for consumers to process |
| One topic can have multiple subscribers | Consumers retrieve messages from a queue |
| Useful for notifications and fan-out | Useful for decoupled work processing |

SNS can also deliver notifications to an SQS queue, which is a common fan-out pattern.


## 9.1. Difference Between Amazon SNS and Amazon SQS

Both Amazon SNS and Amazon SQS are messaging services, but they serve different purposes.

- **Amazon SQS:** Stores messages in a queue until a consumer processes them.
- **Amazon SNS:** Publishes messages to multiple subscribers who receive notifications.

### 9.1.1. Real-World Example

Imagine you are building an online shopping application.

**SQS – Mailbox**

- A customer places an order.
- The order request is stored in an SQS queue.
- Lambda retrieves the message and processes the order.
- If Lambda is busy, the message waits in the queue.

**SNS – Announcement System**

- An order is completed.
- SNS sends notifications to the customer, administrator and other subscribers.
- Multiple subscribers can receive the same notification.

### 9.1.2. SQS vs SNS Comparison

| Feature | Amazon SQS | Amazon SNS |
|---|---|---|
| Full form | Simple Queue Service | Simple Notification Service |
| Purpose | Message queuing | Pub/sub notifications |
| Communication | Queue-based | Publish/Subscribe |
| Message storage | Stores messages until processed or expired | Primarily delivers messages to subscribers |
| Message receiver | Consumer | Subscriber |
| Message delivery | Consumer retrieves messages | Pushes messages to subscribers |
| Multiple receivers | Competing consumers process messages | Multiple subscribers can receive the same message |
| Lambda integration | Lambda polls the queue through event source mapping | Lambda can subscribe to an SNS topic |
| Best use | Background processing | Notifications and event distribution |

### 9.1.3. Architecture Difference

**SQS Architecture**

```text
Producer
   |
   | Sends sorting request
   v
Amazon SQS Queue
   |
   | Event Source Mapping polls the queue
   v
AWS Lambda
   |
   | Processes the message
   v
Sorted Result
```

**SNS Architecture**

```text
Publisher
   |
   | Publishes notification
   v
Amazon SNS Topic
   |
   | Distributes notification
   |
   +----------+----------+
   |          |          |
   v          v          v
 Email       SMS       Lambda
Subscriber Subscriber Subscriber
```

### 9.1.4. In Our Number-Sorting Project

We use both services for different purposes.

| SQS Integration | SNS Integration |
|---|---|
| Sends numbers to the queue | Publishes sorting completion notification |
| Lambda receives the request | Lambda publishes a message to SNS |
| Lambda sorts the numbers | SNS distributes the notification |
| Message is deleted after successful processing | Email subscriber receives the notification |

**Example Workflow:**

1. A user sends `[45, 12, 90, 3]` to SQS.
2. SQS stores the sorting request.
3. Lambda receives the request and sorts the numbers.
4. Lambda publishes a completion message to SNS.
5. SNS sends an email notification to the confirmed subscriber.

### 9.1.5. Can SNS and SQS Work Together?

Yes. SNS and SQS can work together using a pattern called **Fan-out**.

In this pattern:

1. A publisher sends a message to an SNS topic.
2. SNS distributes the message to multiple subscribed SQS queues.
3. Each queue stores its own copy of the message.
4. Different Lambda functions or applications can process messages independently from their respective queues.

### 9.1.6. Remember This for Interviews

- **SQS = Store and process messages.**
- **SNS = Publish and distribute messages.**
- **SQS = Queue-based messaging.**
- **SNS = Publish/Subscribe messaging.**
- **SNS + SQS = Fan-out architecture.**

**In Simple Words:** SQS is like a mailbox where messages wait to be processed, whereas SNS is like an announcement system that distributes messages to multiple subscribers.


## 10. Completion checklist
- [ ] Created `number-sorting-completed`.
- [ ] Created and confirmed an email subscription.
- [ ] Added `sns:Publish` permission to `SortNumbersLambdaExecutionRole`.
- [ ] Added `SNS_TOPIC_ARN` to the Lambda environment variables.
- [ ] Updated and deployed the Lambda code.
- [ ] Invoked Lambda with a sorting request.
- [ ] Received an email containing the sorting result.
- [ ] Explained how Lambda publishes a completion notification.

## 11. Cost and cleanup
SNS requests and deliveries may have charges depending on protocol and usage. Check current AWS pricing and applicable free allowances; they are not unlimited. Keep the exercise to a small number of test messages.

Keep the topic, subscription, environment variable and IAM permission if they will be reused in the final project. Otherwise, after the trainer confirms this lab is complete:
1. Remove the `SNS_TOPIC_ARN` environment variable from Lambda.
2. Detach/delete the `AllowPublishToNumberSortingSNS` inline policy.
3. Delete the test email subscription.
4. Delete `number-sorting-completed` only if it is not needed by a later exercise or the final project.

Do not delete the Lambda function or its shared execution role during this lab; later labs reuse them.
