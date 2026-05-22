# Serverless Order Status Chatbot using Amazon Lex v2 & AWS Lambda

<img width="1366" height="768" alt="lex-test-success" src="https://github.com/user-attachments/assets/5599f67c-5854-4660-a3fc-70e5d692879b" />
<img width="1366" height="768" alt="lex-fulfillment-hook" src="https://github.com/user-attachments/assets/7d691432-2f9f-48e5-a478-86fbb4a23935" />
<img width="1366" height="768" alt="lex-test-pic png" src="https://github.com/user-attachments/assets/f588a98d-a3cc-4582-ba82-04619ec445e5" />

An end-to-end serverless, conversational AI chatbot pipeline designed to automate customer support workflows. The system leverages **Amazon Lex v2** for Natural Language Understanding (NLU) and intent classification, passing extracted slot data securely to an **AWS Lambda** backend for real-time fulfillment and tracking validation.

## 🚀 Architecture Overview

The system architecture follows a decoupled, event-driven serverless pattern:

1. **User Input:** The client initiates a conversation via the Lex Web Test Console/API (e.g., *"Where is my order?"*).
2. **Intent & Slot Extraction:** Amazon Lex parses the utterance, triggers the `CheckOrderStatus` intent, and gathers the required `OrderID` slot.
3. **Lambda Invocation:** Lex structures the conversational state into a structured JSON payload and invokes the `LexOrderHandler` Lambda function.
4. **Backend Processing:** The Python-based Lambda function evaluates the event, extracts the slots, runs validation/fulfillment logic, and returns a formatted response payload back to Lex.

---

## 🛠️ Step-by-Step Configuration Guide

### 1. AWS Lambda Backend Setup
To handle the backend logic without provisioning servers, a Python-based Lambda function was deployed:

* **Function Name:** `LexOrderHandler`
* **Runtime:** Python 3.x
* **Handler:** `lambda_function.lambda_handler`
* **Execution Role Configuration:** The function uses an IAM execution role with the basic `AWSLambdaBasicExecutionRole` policy attached to stream runtime logs directly to Amazon CloudWatch for debugging.

#### Resource-Based Trigger Policy
To allow the Amazon Lex service to securely invoke this function, the following resource-based policy wrapper is automatically attached via the Lex console integration hook:
```json
{
  "Version": "2012-10-17",
  "Id": "default",
  "Statement": [
    {
      "Sid": "lexv2-CustomerSupportBot-Fulfillment-Intent",
      "Effect": "Allow",
      "Principal": {
        "Service": "lex.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:LexOrderHandler"
    }
  ]
}
