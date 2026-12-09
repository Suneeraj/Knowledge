# Session 3A: Amazon SQS — Queue Number-Sorting Requests

**Duration:** 40–50 minutes | **Level:** Beginner

## Learning objectives
- Understand message queues and decoupling.
- Create an Amazon SQS standard queue.
- Give the sorting Lambda permission to consume messages.
- Configure an SQS event source mapping for Lambda.
- Send a sorting request through SQS and verify that Lambda processes it.

## 1. What is Amazon SQS?
Amazon Simple Queue Service (SQS) is a managed message-queuing service. Producers send messages to a queue; consumers retrieve and process them.

A queue separates the part of an application that submits work from the part that processes it.

Important terms:
- **Producer:** Sends a message to the queue.
- **Queue:** Holds messages until they are processed and deleted.
- **Consumer:** Receives and processes messages.
- **Visibility timeout:** The period during which a received message is hidden from other consumers.
- **Message retention:** How long SQS retains a message if it is not deleted.

## 2. Create a queue
1. Open **Amazon SQS** in the AWS Console.
2. Select **Create queue**.
3. Choose **Standard** queue for this beginner exercise.
4. Queue name: `number-sorting-requests`.
5. Keep the default settings for the introductory exercise unless the trainer specifies otherwise.
6. Select **Create queue**.
7. Copy the queue URL and ARN for reference.


## 3. Give the Lambda Execution Role Permission to Consume Messages

The Lambda function uses the IAM execution role `SortNumbersLambdaExecutionRole`.

We will create an **inline IAM policy** to grant the Lambda function permission to receive and delete messages from the existing SQS queue.

### IAM Policy JSON

1. Open **AWS Console → IAM → Roles**.
2. Select `SortNumbersLambdaExecutionRole`.
3. Choose **Add permissions → Create inline policy**.
4. Select the **JSON** editor.
5. Paste the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSQSMessageProcessing",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "YOUR_SQS_QUEUE_ARN"
    }
  ]
}
```

6. Replace `YOUR_SQS_QUEUE_ARN` with the ARN of your existing `number-sorting-requests` queue.
7. Select **Next**.
8. Enter the policy name: `AllowSQSQueueAccess`.
9. Select **Create policy**.
10. Verify that the inline policy is attached to `SortNumbersLambdaExecutionRole`.

### Understanding the IAM Permissions

- `sqs:ReceiveMessage` – Allows Lambda to receive messages from the SQS queue.
- `sqs:DeleteMessage` – Allows Lambda to delete messages after successful processing.
- `sqs:GetQueueAttributes` – Allows Lambda to retrieve queue attributes.

**Note:** Keep the existing `AWSLambdaBasicExecutionRole` policy attached to the Lambda execution role. It provides the CloudWatch Logs permissions required for Lambda execution logging.


1. `AWSLambdaBasicExecutionRole`
2. `AWSLambdaSQSQueueExecutionRole`
## 4. Update the Lambda handler to process SQS messages
An SQS event sent to Lambda has a `Records` array. Each record's `body` contains the message body as a string. Replace the code in `sortNumbers` with the following so it can process SQS event records.

This handler also retains support for the direct test event used in the earlier Lambda lab.

```python
import json

def sort_numbers(numbers):
   

    return sorted(numbers)

def lambda_handler(event, context):
    # SQS-triggered invocation
    if "Records" in event:
        for record in event["Records"]:
            message = json.loads(record["body"])
            numbers = message.get("numbers", [])
            sorted_numbers = sort_numbers(numbers)

            print("SQS message ID:", record.get("messageId"))
            print("Input numbers:", numbers)
            print("Sorted numbers:", sorted_numbers)

        return {"status": "processed"}

    # Direct Lambda test invocation
    numbers = event.get("numbers", [])
    sorted_numbers = sort_numbers(numbers)

    print("Input numbers:", numbers)
    print("Sorted numbers:", sorted_numbers)

    return {
        "original_numbers": numbers,
        "sorted_numbers": sorted_numbers
    }
```

Select **Deploy**.

For this beginner exercise, configure the event source mapping with a batch size of **1** so each invocation processes one message. The code above processes every record in a received batch; if a record raises an error, the invocation fails and the batch can be retried.

## 5. Connect the SQS queue to Lambda
1. Open **Lambda → Functions → sortNumbers**.
2. Select **Add trigger**.
3. Choose **SQS** as the source.
4. Select `number-sorting-requests`.
5. Set **Batch size** to `1`.
6. Keep the other introductory settings at their defaults unless the trainer specifies otherwise.
7. Select **Add**.
8. Confirm that the SQS trigger appears on the Lambda function.

This creates an **event source mapping**. Lambda polls the queue on your behalf and invokes the function when messages are available.

If the trigger cannot be created, check that the queue and function are in the same AWS Region and that the Lambda execution role has `AWSLambdaSQSQueueExecutionRole`.

## 6. Send a sorting request
1. Open **Amazon SQS → Queues → number-sorting-requests**.
2. Choose **Send and receive messages**.
3. In the message body, enter:

```json
{
  "numbers": [45, 12, 90, 3, 27]
}
```

4. Select **Send message**.
5. Confirm that the message was sent.

## 7. Verify that Lambda processed the message
1. Open **Lambda → Functions → sortNumbers → Monitor → View CloudWatch logs**.
2. Open the newest log stream.
3. Look for the SQS message ID, input numbers and sorted numbers.
4. Expected sorted list: `[3, 12, 27, 45, 90]`.
5. Return to the SQS queue and poll for messages. After successful processing, the event source mapping normally deletes the message from the queue.

Receiving a message manually in the SQS console is different from Lambda polling it. For this integration test, send the message and let the Lambda event source mapping process it; do not manually poll the message first.

## 8. Understand the SQS-to-Lambda flow
1. A producer sends a JSON sorting request to `number-sorting-requests`.
2. The Lambda event source mapping polls the queue.
3. Lambda receives the message in the event's `Records` array.
4. The function parses the message body and sorts the numbers.
5. When the invocation succeeds, the event source mapping deletes the message from the queue.

SQS-triggered Lambda processing is asynchronous. The sender does not receive the function's return value directly. In this lab, verify the result in CloudWatch Logs. A later lab can add a result destination such as S3 or a notification such as SNS.


## 5. How SQS Connects to Lambda

It means **Lambda regularly checks the SQS queue to see whether any new messages are waiting to be processed.**

Think of it like this:

- **SQS queue:** A mailbox where sorting requests are stored.
- **Lambda:** A person checking the mailbox for new letters.
- **Event source mapping:** The mechanism that connects Lambda to SQS and manages message retrieval.

### How It Works

1. **Producer sends a message to SQS**

   An application sends a sorting request to the SQS queue.

   Example:

   ```json
   {
     "numbers": [45, 12, 90, 3]
   }
   ```

2. **Lambda checks the SQS queue**

   The event source mapping polls the queue for available messages.

3. **Lambda receives the message**

   AWS passes the message to your Lambda function.

4. **Lambda processes the message**

   Your Python code extracts and sorts the numbers.

   Expected result:

   ```json
   [3, 12, 45, 90]
   ```

8.1 **Message is deleted after successful processing**

   The event source mapping handles deletion after successful processing.

### Important Concepts

- You don't need to write polling code inside your Python Lambda function.
- AWS manages polling through the event source mapping.
- Lambda can receive multiple messages in a batch.
- If processing fails, the message may become visible again after the visibility timeout and be retried.

**In Simple Words:** SQS stores the work, and Lambda automatically checks the queue and processes that work when messages are available.


## 9. Completion checklist
- [ ] Created `number-sorting-requests`.
- [ ] Attached `AWSLambdaSQSQueueExecutionRole` to `SortNumbersLambdaExecutionRole`.
- [ ] Updated and deployed the Lambda handler.
- [ ] Added the SQS trigger with batch size 1.
- [ ] Sent a JSON sorting request to the queue.
- [ ] Verified the sorted output in CloudWatch Logs.
- [ ] Confirmed the successfully processed message is removed from the queue.
- [ ] Explained producer, queue, consumer and event source mapping.

## 10. Cost and cleanup
SQS requests, Lambda invocations and CloudWatch Logs usage may incur charges. Applicable free allowances depend on account eligibility and usage; they are not unlimited. Keep the queue and test volume small.

Keep the queue, event source mapping and IAM permission if they will be reused in the final project. Otherwise, after the trainer confirms this lab is complete:
1. Open the Lambda function and remove the SQS trigger/event source mapping.
2. Delete `number-sorting-requests` if it is not needed later.
3. Detach `AWSLambdaSQSQueueExecutionRole` from `SortNumbersLambdaExecutionRole` only if no later lab needs SQS access.

Do not delete the Lambda function or its shared execution role during this lab; later labs reuse them.
