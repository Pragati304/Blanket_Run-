# Security, Privacy and Cost Controls

## Security checklist
- Never put AWS access keys or secret keys in source code.
- Never commit `.env`, credentials files, or console screenshots containing account details.
- Use Lambda execution roles instead of long-lived access keys.
- Give each Lambda only the DynamoDB actions and table resources it needs.
- Enable HTTPS through API Gateway and Amplify.
- Validate all incoming request fields in Lambda.
- Do not store real beneficiary names, phone numbers, health details, or precise home addresses in the hackathon demo.
- Use fictional sample records for the demo.
- Do not make DynamoDB or other resources publicly accessible.

## Cost safety
- Check AWS Billing and Cost Management before creating resources.
- Check whether your account is on a Free or Paid plan and whether payment details are attached.
- Set a small AWS Budget alert if the account supports it.
- Use small test payloads and avoid unnecessary repeated invocations.
- Avoid NAT Gateway, load balancers, EC2, and always-on resources for this serverless MVP.
- Delete test resources after the event if no longer needed.
- Review the bill and usage dashboard regularly. Budgets/alerts notify you; they do not automatically stop charges.

## IAM guidance
Create a separate execution role for each Lambda where practical. Scope DynamoDB permissions to the specific table and SNS permissions to the specific topic. Do not use administrator permissions for application functions.
