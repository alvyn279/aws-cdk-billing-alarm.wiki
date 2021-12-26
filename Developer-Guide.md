### Functionally testing the CDK construct
This CDK library is slightly special. It holds an app used to test the construct in the `test` directory.

Commands:
- `npm run cdk ls`, builds the test application under `test`
- `nom run cdk deploy TestBillingAlarmStack>