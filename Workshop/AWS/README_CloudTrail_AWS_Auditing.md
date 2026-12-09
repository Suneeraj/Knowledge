# Session 5: AWS CloudTrail — Audit AWS Activity

**Duration:** 35–45 minutes | **Level:** Beginner

## Learning objectives
- Understand the purpose of AWS CloudTrail.
- Distinguish CloudTrail from CloudWatch Logs.
- Open Event history.
- Find and inspect management events.
- Identify who performed an action and when.

## 1. What is AWS CloudTrail?
AWS CloudTrail records AWS account activity as events. It helps answer questions such as:
- Which identity performed an action?
- What API action was performed?
- When did it happen?
- Which service received the request?
- Was the request successful or did it fail?

CloudTrail is an auditing and governance service. It is not the same as application logging.

## 2. CloudTrail and CloudWatch Logs

| Service | Main purpose | Example |
|---|---|---|
| CloudTrail | Audit AWS API activity | Find who created an SQS queue |
| CloudWatch Logs | Store and inspect application/service logs | Read the `print()` output from `sortNumbers` Lambda |

## 3. Open Event history
1. Open **AWS CloudTrail** in the AWS Console.
2. Select **Event history**.
3. Choose a suitable time range that includes actions performed during the training.
4. Review the list of events.
5. Use the lookup filters to find events.

Event history provides a searchable record of recent management events for the Region selected in the console. It is useful for this introductory exercise and does not require creating a trail just to inspect the event history.

## 4. Find training activity
Look for events associated with actions performed during the previous sessions. Depending on what was done, examples may include:
- IAM role or policy creation.
- Lambda function creation or configuration.
- SQS queue creation.
- SNS topic or subscription configuration.
- S3 bucket creation.

Select an event and inspect fields such as:
- **Event name:** The API operation.
- **Event source:** The AWS service that received the request.
- **Event time:** When the event occurred.
- **User identity:** The identity that made the request.
- **AWS Region:** The Region associated with the event.
- **Read-only:** Whether the event is classified as read-only.

The exact events available depend on the actions performed, Region and event history coverage.

## 5. Management events and data events
- **Management events** provide information about management operations on AWS resources, such as creating or changing a resource.
- **Data events** can record data-plane activity, such as certain object-level S3 operations. They are not enabled or collected in the same way as basic Event history and may incur additional charges.

For this beginner session, inspect Event history and management events only. Do not enable S3 data events or create an advanced trail unless the trainer has checked pricing and explicitly approves it.

## 6. Hands-on investigation
1. Open Event history.
2. Find a recent IAM event generated during Session 1.
3. Open it and identify the event name and user identity.
4. Find a Lambda-related management event from Session 2, if available.
5. Find an S3, SNS or SQS management event from the relevant session, if available.
6. Explain what the event tells an auditor.

## 7. Completion checklist
- [ ] Opened CloudTrail Event history.
- [ ] Found a training-related management event.
- [ ] Inspected the event name and source.
- [ ] Identified the user identity and event time.
- [ ] Explained the difference between CloudTrail and CloudWatch Logs.
- [ ] Explained why data events are outside this beginner exercise.

## 8. Cost and cleanup
CloudTrail Event history is available for reviewing recent management events. Creating trails, delivering events to S3 or CloudWatch Logs, and collecting additional event types can have pricing implications. Check current AWS pricing before enabling optional features.

If a temporary trail was created for a demonstration:
1. Confirm it is not used by another application or exercise.
2. Stop or delete it only with trainer approval.
3. Check for and clean up any associated S3 bucket or CloudWatch Logs resources only if they were created specifically for this lab and are no longer needed.

Do not create a trail or enable data-event collection solely for this exercise unless the trainer has reviewed the cost.
