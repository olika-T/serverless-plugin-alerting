# Serverless Plugin Alerting

[![Join the chat](https://badges.gitter.im/martinlindenberg/serverless-plugin-alerting.svg)](https://gitter.im/martinlindenberg/serverless-plugin-alerting?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
[![NPM](https://nodei.co/npm/serverless-plugin-alerting.png?downloads=true)](https://nodei.co/npm/serverless-plugin-alerting/)

This plugin creates CloudWatch alarms and SNS notifications for deployed Lambda functions.

## Compatibility

This plugin targets the legacy Serverless Framework `0.5.x` format (for example `s-project.json` and `s-function.json`).

- Current package version: `0.5.14`
- If you are using a different Serverless major version, use a compatible plugin release.

## Installation

Prerequisites:

- AWS CLI installed and configured
- Serverless Framework installed

References:

- http://docs.aws.amazon.com/cli/latest/userguide/installing.html
- http://www.serverless.com/

Install in your Serverless project:

```bash
cd projectfolder
npm install serverless-plugin-alerting
```

Add the plugin to `s-project.json`:

```json
"plugins": [
    "serverless-plugin-alerting"
]
```

## How It Works

The plugin runs automatically after deployment hooks:

- `functionDeploy` (post)
- `dashDeploy` (post)

Deploy as usual:

```bash
sls function deploy
```

## Configuration Files

You can define alerting in two locations:

- Function-level file: `alerting.json` next to `s-function.json`
- Project-level file: `global-alerting.json` next to `s-project.json`

Both configurations are merged.

- Global alerts are applied to each deployed function.
- Function-level and global definitions are appended together.

## Configuration Structure

The file can contain:

- A single alerting object
- An array of alerting objects (recommended for multiple alert profiles)

Each object may include:

- `notificationTopicStageMapping`
- `metricFilters`
- `subscriptionFilters`
- `alerts`

Example with multiple alert profiles:

```json
[
  {
    "notificationTopicStageMapping": { "dev": "my-topic-dev" },
    "metricFilters": {},
    "subscriptionFilters": {},
    "alerts": {}
  },
  {
    "notificationTopicStageMapping": { "prod": "my-topic-prod" },
    "metricFilters": {},
    "subscriptionFilters": {},
    "alerts": {}
  }
]
```

## Notification Topics

`notificationTopicStageMapping` maps a stage name to an SNS topic name (or full SNS ARN).

Notes:

- Ensure the stage exists: `sls variables list`
- Create missing stages: `sls stage create`
- Topic names are auto-created if they do not exist
- Full SNS ARNs are supported for cross-account/global topics

After alarms are created, notifications are sent to the mapped SNS topics. You can subscribe Lambda functions, Slack integrations, email handlers, or other consumers to those topics.

## Metric Filters

`metricFilters` entries are used to create CloudWatch Logs metric filters.

AWS CLI reference:

- http://docs.aws.amazon.com/cli/latest/reference/logs/put-metric-filter.html

## Subscription Filters

`subscriptionFilters` entries are used to create CloudWatch Logs subscription filters.

AWS CLI reference:

- http://docs.aws.amazon.com/cli/latest/reference/logs/put-subscription-filter.html

## Alerts

`alerts` keys represent metrics to monitor (for example `Duration`, `Errors`).

AWS CLI reference:

- http://docs.aws.amazon.com/cli/latest/reference/cloudwatch/put-metric-alarm.html

Supported customizations include:

- Custom `metricName`
- Custom `dimensions`
- Custom `assignedActions`

Example:

```json
[
  {
    "alerts": {
      "Duration": {
        "description": "Duration alarm",
        "enabled": true,
        "comparisonOperator": "GreaterThanOrEqualToThreshold",
        "evaluationPeriod": 1,
        "alarmNamespace": "AWS/Lambda",
        "alarmPeriod": 60,
        "alarmStatisticType": "Average",
        "alarmThreshold": 500,
        "metricName": "myOwnMetricName",
        "dimensions": [
          {
            "Name": "Resource",
            "Value": "myResourceName"
          },
          {
            "Name": "FunctionName",
            "Value": "myFunctionName"
          }
        ],
        "assignedActions": ["InsufficientData", "OK", "Alarm"]
      }
    }
  }
]
```

Default behavior:

- If `assignedActions` is not provided, the plugin uses all three actions: `InsufficientData`, `OK`, and `Alarm`.
