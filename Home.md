# AWS Lambda launches new managed policies 


Hello, 

AWS makes managed policies available for customers [1]. They are designed to provide permissions for common use cases. AWS Lambda has launched two new managed policies for granting access to Lambda:

1. AWSLambda_FullAccess - Grants full access to Lambda management API actions (such as permission to create a Lambda function), and in some cases, access to other services used to develop and manage Lambda resources [2].
2. AWSLambda_ReadOnlyAccess - Grants read-only access to Lambda resources (such as permission to list all Lambda functions in your account), and in some cases, read-only access to other services used to experience AWS Lambda console [3].

These policies have been created by scoping down existing policies - AWSLambdaFullAccess and AWSLambdaReadOnlyAccess. Additionally, some permissions have been modified to be only allowed if used within the Lambda service. We recommend using the newly launched policies to grant entities access to Lambda since they are better tailored for the intended use cases.

Given the launch of new policies, the existing policies, namely AWSLambdaFullAccess and AWSLambdaReadOnlyAccess, will be deprecated on January 25, 2021. This will not result in any breaking changes. The two old policies will continue to work for all currently attached users, groups, and roles but cannot be attached to any new users, groups, or roles. You can learn more about managed policy deprecation here [4].

We recommend attaching the new policies to all users, groups, and roles. If required, you can also create your own policies for granting additional permissions or for more fine-grained control [5].

If you have any questions, contact AWS Support [6].

[1] https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies
[2] https://console.aws.amazon.com/iam/home?#/policies/arn:aws:iam::aws:policy/AWSLambda_FullAccess
[3] https://console.aws.amazon.com/iam/home#/policies/arn:aws:iam::aws:policy/AWSLambda_ReadOnlyAccess
[4] https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-deprecated.html
[5] https://docs.aws.amazon.com/lambda/latest/dg/access-control-identity-based.html
[6] https://aws.amazon.com/support/

Sincerely,
Amazon Web Services

Amazon Web Services, Inc. is a subsidiary of Amazon.com, Inc. Amazon.com is a registered trademark of Amazon.com, Inc. This message was produced and distributed by Amazon Web Services Inc., 410 Terry Ave. North, Seattle, WA 98109-5210

---
Reference: https://phd.aws.amazon.com/phd/home#/event-log?Event%20ARN=arn:aws:health:global::event/LAMBDA/AWS_LAMBDA_OPERATIONAL_NOTIFICATION/AWS_LAMBDA_OPERATIONAL_NOTIFICATION_d7886f49-6858-469a-9b05-f5bfe6d21ac9&eventID=arn:aws:health:global::event/LAMBDA/AWS_LAMBDA_OPERATIONAL_NOTIFICATION/AWS_LAMBDA_OPERATIONAL_NOTIFICATION_d7886f49-6858-469a-9b05-f5bfe6d21ac9&eventTab=details&layout=vertical