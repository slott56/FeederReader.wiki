There are two choices. One seems to work out nicely.

- A complex lambda. It caches data in an S3 and publishes static HTML to an S3. It uses an SNS to email notifications.

- An EC2 that's started (and cleaned up) by two simple lambdas. 

Both rely on a common underlying lambda scheduler to start processing, and SES-to-SMTP notification.

The profound differences are the level of sophistication and scalability available in a lambda vs. an EC2. 
A lambda lacks storage and is relatively small. An EC2 has a filesystem available and can be very large. 

Since the volume of data seems small and filesystem caching isn't **required**, this appears to be a proper lambda implementation.

# Lambda Implementation

See https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html

Template app: https://github.com/awsdocs/aws-lambda-developer-guide/blob/main/sample-apps/blank-python/README.md

Note that the configuration TOML file is a bit of a sticking point for a lambda.  There are two choices for configuration.

-  The config is part of the app installation -- it's a Python "resource" -- and is part of the installed "fdrdr" app.

-  The config is in an S3 bucket and can be edited through the console.


# EC2 

TBD.

# Lambda Scheduler

See https://docs.aws.amazon.com/lambda/latest/dg/services-cloudwatchevents-expressions.html

# SNS to SMTP -- Primitive

An SNS topic can be connected to email. It is, however, severely limited in what it can present.

See https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html

# SES to SMTP -- Much nicer

See https://docs.aws.amazon.com/ses/latest/dg/send-email-smtp.html

Via SES, we can use proper templating to provide HTML-formatted email.