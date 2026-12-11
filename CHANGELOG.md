## [unreleased]

### 🚀 Features

- Refactor CloudFormation templates for Lambda function deployment
- Add initial CloudFormation parameters for Lambda function configuration
- Enhance CloudFormation template with CommaDelimitedList parameters and optional CI suffix for Lambda function naming
- Implement hybrid IAM role management for CI/CD and production deployments in CloudFormation template
- Update CloudFormation templates and parameters for Lambda function configuration
- Add Kinesis Data Stream event source support in CloudFormation template
- Restore push and pull_request triggers in CI workflow for CloudFormation
- Update CloudFormation template to include Kinesis event source role management
- Add optional SQS queue event source support in CloudFormation template
- Remove SQS message retention period from CloudFormation parameters
- Add optional CUSTOM environment variable support in CloudFormation template
- Update Lambda function handler and enhance boilerplate code for better usability
- Update default Lambda function handler to use 'lambda_function.handler'
- Enhance CloudFormation template with organized parameter groups and labels for improved usability

### 🐛 Bug Fixes

- *(ci)* Update reusable workflow reference to use main branch
- Uncomment push and pull_request triggers in CI workflow
- Update the default value for the parameter CreateKinesisStream to`false`

### ⚙️ Miscellaneous Tasks

- Document conditional Kinesis policy on Lambda execution role
- Remove semantic release configuration and related scripts
