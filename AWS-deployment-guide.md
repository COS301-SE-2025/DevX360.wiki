# AWS Deployment Guide

## Overview

DevX360 is deployed on AWS using a serverless architecture that provides scalability, cost-effectiveness, and high availability. The deployment includes the backend API, data collection services, and MCP server integration.

## Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CloudFront    │    │   API Gateway   │    │   Lambda        │
│   (Frontend)    │    │   (Routing)     │    │   (Backend)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       ▼
         │                       │              ┌─────────────────┐
         │                       │              │   MongoDB       │
         │                       │              │   Atlas         │
         │                       │              └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   S3 Bucket     │    │   CloudWatch    │    │   GitHub API    │
│   (Static)      │    │   (Logs)        │    │   (Data)        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## AWS Services Used

### Core Services
- **AWS Lambda**: Serverless backend API execution
- **API Gateway**: HTTP API routing and management
- **S3**: Static frontend hosting
- **CloudFront**: CDN for global content delivery

### Data & Storage
- **MongoDB Atlas**: Database service (external)
- **SSM Parameter Store**: Environment variable management
- **CloudWatch**: Logging and monitoring

### Security & Access
- **IAM**: Role-based access control
- **VPC**: Network isolation (if needed)
- **Secrets Manager**: Secure credential storage

## Deployment Process

### Prerequisites
- AWS CLI installed and configured
- SAM CLI installed
- Node.js 18+ for local development
- MongoDB Atlas account

### 1. Environment Setup

#### Install AWS SAM CLI
```bash
# macOS
brew install aws-sam-cli

# Linux
pip install aws-sam-cli

# Windows
# Download from AWS website
```

#### Configure AWS CLI
```bash
aws configure
# Enter your AWS Access Key ID
# Enter your AWS Secret Access Key
# Enter your default region (e.g., us-east-1)
# Enter your default output format (json)
```

### 2. Environment Variables Setup

#### Create SSM Parameters
```bash
# Database URL
aws ssm put-parameter \
  --name "/devx360/api/DB_URL" \
  --value "mongodb+srv://username:password@cluster.mongodb.net/devx360" \
  --type "SecureString"

# GitHub Tokens
aws ssm put-parameter \
  --name "/devx360/api/GITHUB_TOKEN_1" \
  --value "ghp_your_token_here" \
  --type "SecureString"

aws ssm put-parameter \
  --name "/devx360/api/GITHUB_TOKEN_2" \
  --value "ghp_your_second_token_here" \
  --type "SecureString"

# JWT Secret
aws ssm put-parameter \
  --name "/devx360/api/JWT_SECRET" \
  --value "your-jwt-secret-here" \
  --type "SecureString"

# MCP API Token
aws ssm put-parameter \
  --name "/devx360/api/MCP_API_TOKEN" \
  --value "your-mcp-token-here" \
  --type "SecureString"

# GitHub OAuth (if using)
aws ssm put-parameter \
  --name "/devx360/api/GITHUB_CLIENT_ID" \
  --value "your-github-client-id" \
  --type "SecureString"

aws ssm put-parameter \
  --name "/devx360/api/GITHUB_CLIENT_SECRET" \
  --value "your-github-client-secret" \
  --type "SecureString"
```

### 3. SAM Template Configuration

#### template.yaml Structure
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: DevX360 API Serverless Application

Globals:
  Function:
    Timeout: 30
    MemorySize: 512
    Runtime: nodejs18.x
    Environment:
      Variables:
        NODE_ENV: production

Parameters:
  Stage:
    Type: String
    Default: dev
    Description: Deployment stage

Resources:
  ApiFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: lambda.handler
      CodeUri: .
      Environment:
        Variables:
          DB_URL: !Sub "{{resolve:ssm:/devx360/api/DB_URL}}"
          GITHUB_TOKEN_1: !Sub "{{resolve:ssm:/devx360/api/GITHUB_TOKEN_1}}"
          GITHUB_TOKEN_2: !Sub "{{resolve:ssm:/devx360/api/GITHUB_TOKEN_2}}"
          JWT_SECRET: !Sub "{{resolve:ssm:/devx360/api/JWT_SECRET}}"
          MCP_API_TOKEN: !Sub "{{resolve:ssm:/devx360/api/MCP_API_TOKEN}}"
      Events:
        RootPath:
          Type: HttpApi
          Properties:
            ApiId: !Ref ApiGateway
            Path: /
            Method: ANY
        Proxy:
          Type: HttpApi
          Properties:
            ApiId: !Ref ApiGateway
            Path: /{proxy+}
            Method: ANY
      Policies:
        - SSMParameterReadPolicy:
            ParameterName: "/devx360/api/*"
```

### 4. Deployment Commands

#### Build the Application
```bash
sam build
```

#### Deploy to AWS
```bash
sam deploy --guided
```

#### Deploy with Existing Configuration
```bash
sam deploy
```

### 5. Frontend Deployment

#### Build Frontend
```bash
cd devx360-react
npm run build
```

#### Deploy to S3
```bash
aws s3 sync dist/ s3://your-bucket-name --delete
```

#### Configure CloudFront
```bash
# Create CloudFront distribution
aws cloudfront create-distribution \
  --distribution-config file://cloudfront-config.json
```

## Configuration Files

### samconfig.toml
```toml
version = 0.1
[default]
[default.deploy]
[default.deploy.parameters]
stack_name = "devx360-api"
s3_bucket = "devx360-deployments"
s3_prefix = "api"
region = "us-east-1"
confirm_changeset = true
capabilities = "CAPABILITY_IAM"
parameter_overrides = "Stage=dev"
```

### .lambdaignore
```
node_modules/sharp
devx360-react/
*.md
.git/
.aws-sam/
__tests__/
*.test.js
.env
.env.local
.env.production
```

## Monitoring and Logging

### CloudWatch Logs
- **Log Group**: `/aws/lambda/devx360-api-ApiFunction-*`
- **Retention**: 14 days (configurable)
- **Log Level**: INFO, ERROR, DEBUG

### CloudWatch Metrics
- **Invocation Count**: Number of function invocations
- **Duration**: Function execution time
- **Error Rate**: Percentage of failed invocations
- **Throttles**: Number of throttled invocations

### Custom Metrics
```javascript
// Example custom metric
const cloudwatch = new AWS.CloudWatch();
await cloudwatch.putMetricData({
  Namespace: 'DevX360/API',
  MetricData: [{
    MetricName: 'GitHubAPICalls',
    Value: 1,
    Unit: 'Count'
  }]
}).promise();
```

## Security Configuration

### IAM Roles
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": "arn:aws:ssm:*:*:parameter/devx360/api/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

### API Gateway Security
- **API Keys**: Optional for rate limiting
- **CORS**: Configured for frontend access
- **Authentication**: JWT-based for protected endpoints

## Cost Optimization

### Lambda Optimization
- **Memory**: Start with 512MB, adjust based on usage
- **Timeout**: Set appropriate timeouts (30s max)
- **Provisioned Concurrency**: Only if needed for consistent performance

### API Gateway Optimization
- **Caching**: Enable caching for static responses
- **Compression**: Enable compression for responses
- **Request Validation**: Reduce unnecessary processing

### CloudWatch Optimization
- **Log Retention**: Set appropriate retention periods
- **Custom Metrics**: Only create necessary custom metrics
- **Alarms**: Set up cost-aware alarms

## Troubleshooting

### Common Issues

#### 1. Lambda Timeout
```bash
# Check CloudWatch logs
aws logs describe-log-groups --log-group-name-prefix "/aws/lambda/devx360"

# Increase timeout in template.yaml
Timeout: 60  # seconds
```

#### 2. Environment Variables Not Loading
```bash
# Check SSM parameters
aws ssm get-parameter --name "/devx360/api/DB_URL" --with-decryption

# Verify IAM permissions
aws iam get-role-policy --role-name DevX360LambdaRole --policy-name SSMParameterRead
```

#### 3. API Gateway CORS Issues
```javascript
// Add CORS headers in lambda handler
const headers = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token',
  'Access-Control-Allow-Methods': 'GET,POST,PUT,DELETE,OPTIONS'
};
```

### Debug Commands
```bash
# Check deployment status
sam list stack-outputs --stack-name devx360-api

# View function logs
sam logs --name ApiFunction --stack-name devx360-api --tail

# Test function locally
sam local start-api
```

## Scaling Considerations

### Auto Scaling
- **Concurrent Executions**: Lambda auto-scales up to account limits
- **API Gateway**: Handles high request volumes automatically
- **Database**: MongoDB Atlas provides auto-scaling

### Performance Monitoring
- **X-Ray Tracing**: Enable for request tracing
- **Custom Dashboards**: Create CloudWatch dashboards
- **Alerting**: Set up alarms for critical metrics

## Backup and Recovery

### Database Backups
- **MongoDB Atlas**: Automated daily backups
- **Point-in-time Recovery**: Available for recent data
- **Cross-region Replication**: For disaster recovery

### Code Backups
- **Git Repository**: Primary code backup
- **S3 Versioning**: Enable for deployment artifacts
- **Lambda Versions**: Automatic versioning of function code

## Maintenance

### Regular Tasks
- **Security Updates**: Keep dependencies updated
- **Log Rotation**: Monitor CloudWatch log retention
- **Cost Review**: Monthly cost analysis
- **Performance Review**: Quarterly performance assessment

### Updates and Deployments
```bash
# Update environment variables
aws ssm put-parameter --name "/devx360/api/DB_URL" --value "new-value" --overwrite

# Redeploy application
sam build && sam deploy

# Rollback if needed
sam deploy --parameter-overrides Stage=previous-version
```
