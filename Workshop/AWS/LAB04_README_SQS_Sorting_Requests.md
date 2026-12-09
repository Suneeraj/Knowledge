# Session 3A: Amazon SQS — Queue Number-Sorting Requests

**Duration:** 35–45 minutes | **Level:** Beginner

## Learning objectives
- Understand message queues and decoupling.
- Create an Amazon SQS queue.
- Send, receive and delete a test message.
- Understand how SQS can trigger a Lambda function.

## 1. What is Amazon SQS?
Amazon Simple Queue Service (SQS) is a managed message-queuing service. Producers send messages to a queue; consumers retrieve and process them.

A queue helps separate the part of an application that submits work from the part that processes it.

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
7. Copy the queue URL for reference.

## 3. Send a sorting request
1. Open the queue.
2. Choose **Send and receive messages**.
3. In the message body, enter:

```json
{
  "numbers": [45, 12, 90, 3, 27]
}
```

4. Select **Send message**.
5. Confirm that the message was sent.

## 4. Receive and inspect the message
1. In **Receive messages**, select **Poll for messages**.
2. Open the received message.
3. Inspect its body and attributes.
4. Notice that receiving a message does not immediately delete it.
5. For this manual exercise, select the message and choose **Delete** after inspection.

**Expected message body:**

```json
{
  "numbers": [45, 12, 90, 3, 27]
}
```

## 5. How SQS connects to Lambda
In the integrated application:
1. A producer sends a sorting request to SQS.
2. Lambda is configured with an SQS event source mapping.
3. Lambda receives batches of messages and processes them.
4. After successful processing, messages are deleted by the event source mapping.

The Lambda execution role needs permission to consume messages from the queue. The configuration also requires an appropriate event source mapping. We will configure and test this integration during the project integration exercise.

## 6. SQS versus SNS
- **SQS:** Holds messages for consumers to process.
- **SNS:** Publishes messages to subscribers.
- SQS is commonly used for queue-based processing; SNS is commonly used for fan-out notifications. SNS can also deliver messages to SQS queues.

## 7. Completion checklist
- [ ] Created `number-sorting-requests`.
- [ ] Sent a JSON sorting request.
- [ ] Received and inspected the message.
- [ ] Deleted the test message.
- [ ] Explained producer, queue and consumer.
- [ ] Explained how an SQS event source mapping connects SQS to Lambda.

## 8. Cost and cleanup
SQS has request-based pricing and applicable free usage allowances; check current pricing and account eligibility. Keep message volume low for the lab.

After the trainer confirms the exercise is complete:
1. Delete the `number-sorting-requests` queue if it is not needed for the integration project.
2. Do not delete a queue that a later exercise will use.
