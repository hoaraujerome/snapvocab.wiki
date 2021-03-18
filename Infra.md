cdk synth --context account=<account> --context region=ca-central-1

Where account = aws sts get-caller-identity


* S3 / Cloudfront
https://blog.dennisokeeffe.com/blog/2020-11-04-deploying-websites-to-aws-s3-with-the-cdk/

* Cloudfront / Gateway
https://dev.to/evnz/single-cloudfront-distribution-for-s3-web-app-and-api-gateway-15c3

* Useful CDK commands
npm run build compile typescript to js
npm run watch watch for changes and compile
npm run test perform the jest unit tests
cdk deploy deploy this stack to your default AWS account/region
cdk diff compare deployed stack with current state
cdk synth emits the synthesized CloudFormation template