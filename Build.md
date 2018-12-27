# Project build

Project build is managed with Maven.

## Cloning and building this project

```
git clone https://github.com/dmi3aleks/TradingSimulator

cd TradingSimulator

mvn package
```

## Deployment

### Manual

Pick a WAR file produced by "mvn package" and upload it to Tomcat using Management Console.

### Automated

### Prerequisites

  * AWS CLI is installed and configured with access ID and secret key.

### Triggering artifact export to AWS S3 bucket

```
export AWS_REGION=ap-northeast-1
mvn deploy -DAWS_DEFAULT_REGION=$AWS_REGION
```
