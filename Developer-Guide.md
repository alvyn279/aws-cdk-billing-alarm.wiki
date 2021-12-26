### Functionally testing the CDK construct
This CDK library is slightly special. It holds an app used to test the construct in the `test` directory.

Commands:
- `nom run build`, builds the test application defined under `test`
- `npm run cdk ls`, get the stack name
- `nom run cdk deploy TestBillingAlarmStack>