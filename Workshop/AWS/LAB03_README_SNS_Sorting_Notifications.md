# Session 3B: Amazon SNS — Number-Sorting Notifications

**Duration:** 30–40 minutes | **Level:** Beginner

## Learning objectives
- Understand publish/subscribe messaging.
- Create an SNS topic.
- Subscribe an email endpoint.
- Confirm a subscription.
- Publish a test notification.
- Understand how Lambda can publish a completion notification.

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
7. Copy the topic ARN for later use.

## 3. Create an email subscription
1. Open the `number-sorting-completed` topic.
2. Select **Create subscription**.
3. Protocol: **Email**.
4. Endpoint: enter an email address you control.
5. Select **Create subscription**.
6. Open the confirmation email.
7. Follow the confirmation link.
8. Return to SNS and verify that the subscription status is confirmed.

Do not use another person's email address without permission.

## 4. Publish a test notification
1. Open the topic.
2. Select **Publish message**.
3. Subject: `Number sorting test`.
4. Message body:

```json
{
  "status": "COMPLETED",
  "message": "Number sorting completed successfully"
}
```

5. Select **Publish message**.
6. Check the subscribed email inbox.

## 5. How SNS connects to the sorting Lambda
In the integrated application:
1. Lambda receives a sorting request.
2. Lambda sorts the numbers.
3. After successful processing, Lambda publishes a message to the SNS topic.
4. SNS sends the notification to confirmed subscribers.

The Lambda execution role must have `sns:Publish` permission scoped to the intended topic ARN. The function must also be configured with the topic ARN, for example as an environment variable.

## 6. SNS versus SQS
| SNS | SQS |
|---|---|
| Pub/sub messaging | Message queue |
| Pushes messages to subscribers | Holds messages for consumers to poll/process |
| One topic can have multiple subscribers | Messages are consumed from a queue |
| Useful for notifications and fan-out | Useful for decoupled work processing |

SNS can deliver notifications to an SQS queue, which is a common fan-out pattern.

## 7. Completion checklist
- [ ] Created `number-sorting-completed`.
- [ ] Created an email subscription.
- [ ] Confirmed the subscription.
- [ ] Published a test message.
- [ ] Received the email.
- [ ] Explained how Lambda can publish a completion notification.

## 8. Cost and cleanup
SNS delivery and request pricing depends on protocol and usage. Check current AWS pricing and applicable free allowances. Keep the exercise to a small number of messages.

After the trainer confirms the exercise is complete:
1. Delete the test subscription if it is no longer needed.
2. Delete the `number-sorting-completed` topic only if it is not needed for the integration project.
