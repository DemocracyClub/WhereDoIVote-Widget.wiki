## Stats

The widget is static and deployed to S3, so it doesn't keep its own logs, but it hits the developers.democracyclub.org.uk API on every request. This means we can look at API hits from the widget's API key to monitor usage.

We also report the site we're embedded on when we make an API request. We can run this query in [CloudWatch Insights](https://eu-west-2.console.aws.amazon.com/cloudwatch/home?region=eu-west-2) to get requests by source URL

```
fields @timestamp, @message, queryStringParameters.utm_source
| sort @timestamp desc
| filter @message like /(?i)(api\/v1)./ and httpMethod = 'GET'
| filter queryStringParameters.utm_medium="widget"
| stats count() by queryStringParameters.utm_source
```
NB this should probably look more like:
```
fields @timestamp, @message
| sort @timestamp desc
| filter @message like /(?i)("Authorization":"Token)./
| parse @message /.*Token (?<@token>[^\"]+).*/
| stats count() by @token
```
Since we moved away from zappa. And you need to remember to turn it on in AWS. Old one left because it might be relevant in the future.

Note this is raw number of requests.
