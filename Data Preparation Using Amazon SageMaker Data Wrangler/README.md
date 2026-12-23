# Data Preparation Using Amazon SageMaker Data Wrangler

## Overview

This AWS SimuLearn lab aligns with **Domain 1** of the AWS Certified Machine Learning Engineer - Associate (**MLA-C02**) certification.

In this guided, scenario-based assignment, you act as an ML engineer at AnyCompany Consulting. You review a customer's requirements, design an AWS solution, and build the proposed solution in a live AWS Management Console environment.

The lab provides practical experience with AWS services and workflows used to prepare and analyze machine learning data.

## Learning Objectives

By completing this lab, you will:

- Launch Amazon SageMaker Data Wrangler in Amazon SageMaker Studio.
- Explore and assess data quality with visualizations and analysis tools.
- Build a SageMaker Data Wrangler data flow.
- Export prepared data to an Amazon S3 bucket.
- Use data preparation techniques to support targeted, efficient marketing.

## Scenario

As an ML engineer at AnyCompany Consulting, you are developing a machine learning solution to identify bank customers who are likely to make term deposits.

The goal is to improve marketing efficiency and customer satisfaction by helping the bank focus its outreach on customers with the highest likelihood of responding.

## Services Used

| Service | Purpose |
| --- | --- |
| Amazon SageMaker Studio | Provides the development environment for SageMaker tools |
| Amazon SageMaker Data Wrangler | Imports, explores, transforms, and prepares data |
| Amazon S3 | Stores exported, prepared data |

## Lab Workflow

1. **Launch the environment**

   Open Amazon SageMaker Studio and start SageMaker Data Wrangler.

2. **Review and understand the data**

   Import the customer dataset and use visualizations to understand distributions, relationships, and potential data quality issues.

3. **Generate insights**

   Assess data quality and review insights that can inform the data preparation process.

4. **Create a data flow**

   Apply transformations and configure the steps needed to prepare the dataset for machine learning.

5. **Export prepared data**

   Export the resulting data to an Amazon S3 bucket.

## How AWS SimuLearn Works

AWS SimuLearn uses generative AI to support scenario-based practice of professional communication and problem-solving skills:

- Interact with AI-generated fictional customers.
- Receive feedback from an AI quiz agent based on your responses.
- Use Dr. Newton, an AI helper agent, for guidance when needed.
- Complete a live AWS console lab after the solution-design conversation.
- Validate the resulting AWS solution in the lab environment.

## Exam Preparation

This lab is one of four steps in the exam preparation plan for:

**AWS Certified Machine Learning Engineer - Associate (MLA-C02)**

The complete exam preparation plan includes exam-style questions, videos covering each exam domain and task statement, practice assessments, hands-on labs, flashcards, and domain-based AWS training. Some content may require an AWS Skill Builder subscription.



Amazon SageMaker Data Wrangler reduces data preparation time for tabular, image, and text data from weeks to minutes. It provides an end-to-end solution to import, prepare, transform, featurize, and analyze data. Key capabilities include: connecting to data sources such as Amazon S3, Amazon Athena, and Amazon Redshift; a built-in Data Quality and Insights Report that detects anomalies, missing values, and duplicates; visualization tools such as histograms, scatter plots, and correlation matrices; over 300 prebuilt transformations; a visual and natural language interface that requires little to no coding; and a Quick Model analysis to validate preprocessing early. Data flows can also be duplicated and integrated into ML workflows, and prepared data can be exported to Amazon S3.
References
https://docs.aws.amazon.com/sagemaker/latest/dg/canvas-...-prep.html
https://docs.aws.amazon.com/sagemaker/latest/dg/data-wr...ngler.html


Solution Request
Prepare data for analysis by using SageMaker Data Wrangler to apply one-hot encoding to specified columns, drop unnecessary columns, and export the cleaned data to the designated S3 bucket.

Step : 1
Amazon SageMaker Data Wrangler is a feature of Amazon SageMaker Canvas that provides an end-to-end solution to import, prepare, transform, featurize, and analyze data.

Step : 2
With SageMaker Data Wrangler, users can connect to various data sources, such as Amazon Simple Storage Service (Amazon S3), Amazon Athena, Amazon Redshift, or over 50 third-party data sources. In this solution, raw CSV data is imported into SageMaker Data Wrangler by selecting the appropriate source.

Step : 3
The SageMaker Data Wrangler built-in data quality and insights report is used to evaluate the initial state of loaded data. This report helps check data types and identify any anomalies, missing values, or duplicate rows to make sure the data is ready for preprocessing.

Step : 4
Various visualization tools are available in SageMaker Data Wrangler, such as histograms, scatter plots, and correlation matrices. These tools help clarify data distribution, identify outliers, and recognize patterns or trends in the dataset.

Step : 5
Over 300 prebuilt transformations are available in SageMaker Data Wrangler to clean and prepare data. These transformations can help handle missing values, normalize or scale data, encode categorical variables, and balance class distributions. For more customized preprocessing, PySpark, SQL, or pandas can be used to write transformations.

Step: 6
The dataset can be enhanced by creating new features to improve the model's performance. SageMaker Data Wrangler supports text vectorization, date-time feature extraction, and any domain-specific feature engineering required for the dataset.

Step: 7
Before finalizing data preprocessing, a Quick Model analysis can be run in SageMaker Data Wrangler to assess the predictive power of the dataset. This step helps identify key features and provide an early estimate of the model's accuracy, which is useful to validate the quality of the preprocessing steps.

Step: 8
After data prep is completed, the cleaned and transformed data can be exported to a desired destination, such as Amazon S3, to make it ready for machine learning model training in SageMaker or other tools.


![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)

## Practice:
Concept
In this practice lab, you will:

Launch Amazon SageMaker Data Wrangler in SageMaker Canvas and import data from an S3 bucket.
Generate insights and assess data quality by using visualizations.
Create a data flow for machine learning data preparation steps.
Clean, transform, and export data to an S3 bucket.

Practice Lab Goals
Launch Amazon SageMaker Data Wrangler in SageMaker Canvas and import data from an S3 bucket.
Generate insights and assess data quality by using visualizations.
Create a data flow for machine learning data preparation steps.
Clean, transform, and export data to an S3 bucket.