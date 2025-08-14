# AWS Setup

A walkthrough of creating an AWS account, utilizing IAM, setting up an AWS budget, and taking a closer look at Dynamo DB.

## Summary

### Account Creation

I created an AWS account, which is the root account. When creating this root account, it is important to keep up with login credentials and to also set up an IAM user account. The IAM user account has Administrator access and is used for daily work tasks.

### AWS Budget

It's important to configure a monthly budget so we can get notifications if we go over budget when utilizing apps and functions within AWS. I made sure to give billing permissions to the IAM admin account as well, since this is our daily user account.

![alt text](aws-budget.png)

### DynamoDB Exploration

After configuring accounts, permissions, and budgets within AWS, we spent some time reviewing the DynamoDB documentation. I was really surprised to find how fast it is, even when scaled up to massive amounts of requests and enormous table sizes. According to the [docs](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) :

> "DynamoDB continuously serves hundreds of customers with tables that have peak traffic of over half a million requests per second. It also serves hundreds of customers whose table sizes exceed 200 TB, and processes over one billion requests per hour."