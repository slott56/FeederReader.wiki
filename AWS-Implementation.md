This is a candidate for an AWS Lambda that caches data in an S3 and publishes static HTML to an S3.

The "reader" gathers URLs and saves them to an S3 organized by date.

The "publisher" builds static HTML from the saved data when something changes.

# Lambda Scheduler

See https://docs.aws.amazon.com/lambda/latest/dg/services-cloudwatchevents-expressions.html
