There are two choices that seem to be good.

- A complex lambda. It caches data in an S3 and publishes static HTML to an S3. It uses an SNS to email notifications.

- An EC2 that's started (and cleaned up) by two simple lambdas. 

Both rely on a common underlying lambda scheduler to start processing, and SNS-to-SMTP notification.

The profound difference is the level of sophistication available in a lambda vs. an EC2. An EC2 has a filesystem available. A lambda does not. Since the volume of data is small and filesystem caching isn't **required**, this appears to be a proper lambda implementation.

# Lambda Implementation

See https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html

Template app: https://github.com/awsdocs/aws-lambda-developer-guide/blob/main/sample-apps/blank-python/README.md

# Lambda Scheduler

See https://docs.aws.amazon.com/lambda/latest/dg/services-cloudwatchevents-expressions.html

# SNS to SMTP -- Primitive

See https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html

# SES to SMTP -- Much nicer

See https://docs.aws.amazon.com/ses/latest/dg/send-email-smtp.html