# Lab 10: Knowledge check

**Take the screenshot for question 1, and answer question 2 below it, in your own words, in one to three sentences.** Replace the `...` below **Your answer:** with your text.

## 1. From the URL to the function

A classmate calls `${API}books/pg74.txt` and gets an error. To help, you need to know which Lambda function answered the request. In the **AWS Console**, open **API Gateway** → **APIs** → `book-analyzer` → **Resources**, click the `GET` method under `/books/{key}`, and look at its **Integration request**: the setting that tells API Gateway where to pass the request.

Take a screenshot that shows the integration request and the Lambda function it names, and save it as `results/api-gateway.png`.

## 2. Which Lambda function answers the request?

Name the Lambda function from your screenshot. Why did Chalice create this function instead of using `book-analyzer-dev-analyze_new_book` from Lab 07?

**Your answer:**

The Lambda function from the screenshot is book-analyzer-dev.
Chalice created a new function because this lab created a separate app than lab 7, using a different `chalice deploy` command. In addition, it responds to a different trigger; in lab 7, the function was triggered by additions/changes made to the S3 bucket, in lab 10, the lambda function is triggered by an HTTP request (which is received by API Gateway). Lastly, the two functions perform different tasks; the lab 7 lambda function makes changes to the book database, whereas the lab 10 function only reads it.
