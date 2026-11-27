# ⚡ AWS DynamoDB - Serverless NoSQL Project

![DynamoDB](banner.png)

> Millisecond Speed. Infinite Scale. Zero Server Management.

## 📌 Overview
This project shows how to build a fast, scalable backend using **Amazon DynamoDB** - AWS's fully managed NoSQL database.

## ✨ Features
- ⚡ Single-Digit Millisecond Latency
- 🔄 Auto-Scaling - On-Demand & Provisioned
- 🗂️ Single-Table Design (PK + SK)
- ⏳ TTL for Auto-Expiry (Sessions, Carts)
- 🔗 DynamoDB Streams + Lambda Trigger
- 💰 Pay-Per-Use Pricing

## 🏗️ Architecture
API Gateway → Lambda → DynamoDB Table → DynamoDB Streams → Lambda (Auto Action)

## 🗂️ Table Design Example
**Table:** Users

| PK | SK | Attribute |
| --- | --- | --- |
| USER#123 | PROFILE | status: active |
| USER#123 | ORDER#45 | total: 99.99 |

## 🚀 Quick Start
```bash
# Create Table
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions AttributeName=PK,AttributeType=S AttributeName=SK,AttributeType=S \
  --key-schema AttributeName=PK,KeyType=HASH AttributeName=SK,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

# Put Item
aws dynamodb put-item --table-name Users \
  --item '{"PK":{"S":"USER#123"},"SK":{"S":"PROFILE"},"email":{"S":"dev@example.com"}}'

# Get Item
aws dynamodb get-item --table-name Users \
  --key '{"PK":{"S":"USER#123"},"SK":{"S":"PROFILE"}}'
