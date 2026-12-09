# Session 5: AWS CloudTrail — Audit AWS Activity

**Duration:** 35–45 minutes | **Level:** Beginner

## Learning objectives
- Understand the purpose of AWS CloudTrail.
- Distinguish CloudTrail from CloudWatch Logs.
- Open Event history.
- Find and inspect management events generated during the individual service labs.
- Identify who performed an action and when.
- Understand why runtime data events may not appear in basic Event history.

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
| CloudTrail | Audit AWS API activity | Find who created an SQS queue or changed a Lambda configuration |
| CloudWatch Logs | Store and inspect application/service logs | Read the input and sorted output printed by `sortNumbers` |

## 3. Open Event history
1. Open **AWS CloudTrail** in the AWS Console.
2. Select **Event history**.
3. Choose a suitable time range that includes actions performed during the training.
4. Confirm that you are viewing the Region used for the service labs.
5. Review the list of events.
6. Use lookup filters such as **Event name**, **Event source** or **Username** to find events.

Event history provides a searchable record of recent management events for the selected Region. It is useful for this introductory exercise and does not require creating a trail just to inspect the event history.

## 4. Find events from the training labs
Look for management events associated with actions performed during the previous sessions. Depending on the actions and the console/API operations recorded, examples may include:
- IAM role or policy creation and updates.
- Lambda function creation or configuration changes.
- SQS queue creation or configuration changes.
- SNS topic or subscription creation and configuration.
- S3 bucket creation or configuration.

Select an event and inspect fields such as:
- **Event name:** The API operation.
- **Event source:** The AWS service that received the request.
- **Event time:** When the event occurred.
- **User identity:** The identity that made the request.
- **AWS Region:** The Region associated with the event.
- **Read-only:** Whether the event is classified as read-only.

The exact events available depend on the actions performed, Region and Event history coverage. If an event is not visible, try a wider time range and verify the Region.

## 5. Management events versus data events
- **Management events** provide information about management operations on AWS resources, such as creating, configuring or deleting a resource.
- **Data events** can record data-plane activity, such as certain object-level S3 operations. They are not enabled or collected in the same way as basic Event history and may incur additional charges.

Important for these labs: do not assume that every runtime action will appear in basic Event history. For example, an S3 `PutObject` operation, an SQS message send/receive, or an SNS publish is a data-plane action and may require separately configured data-event logging or other supported event collection. The basic exercise does not enable these additional event types.

For this beginner session, inspect Event history and management events only. Do not enable S3 data events or create an advanced trail unless the trainer has checked pricing and explicitly approves it.

## 6. Hands-on investigation
1. Open Event history.
2. Find a recent IAM management event generated during Session 1.
3. Open it and identify the event name, event source and user identity.
4. Find a Lambda management event from Session 2, if available.
5. Find an SQS queue or event source mapping configuration event from the SQS lab, if available.
6. Find an SNS topic or subscription configuration event from the SNS lab, if available.
7. Find an S3 bucket configuration event from the S3 lab, if available.
8. Explain what one selected event tells an auditor.
9. Compare the CloudTrail event with the Lambda execution output in CloudWatch Logs.

Do not treat the absence of a runtime message or object-write event in Event history as proof that the integration did not run. Use the service's own evidence for runtime processing: CloudWatch Logs for Lambda, the S3 object list for stored results, and the confirmed email for SNS delivery.

## 7. Completion checklist
- [ ] Opened CloudTrail Event history in the correct Region.
- [ ] Found a training-related management event.
- [ ] Inspected the event name and source.
- [ ] Identified the user identity and event time.
- [ ] Compared CloudTrail with CloudWatch Logs.
- [ ] Explained why some runtime data-plane actions may not appear in basic Event history.
- [ ] Explained why data-event collection is outside this beginner exercise.

## 8. Cost and cleanup
CloudTrail Event history is available for reviewing recent management events. Creating trails, delivering events to S3 or CloudWatch Logs, and collecting additional event types can have pricing implications. Check current AWS pricing before enabling optional features.

If a temporary trail was created for a demonstration:
1. Confirm it is not used by another application or exercise.
2. Stop or delete it only with trainer approval.
3. Check for and clean up any associated S3 bucket or CloudWatch Logs resources only if they were created specifically for this lab and are no longer needed.

Do not create a trail or enable data-event collection solely for this exercise unless the trainer has reviewed the cost.
