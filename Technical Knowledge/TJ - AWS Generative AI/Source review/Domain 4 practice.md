# Domain 4 practice

## Printed page 297

Sample Questions: Operational Efficiency & Optimization for GenAI Applications

1. A global e-commerce enterprise is preparing a major product launch and requires a large-scale system for
continuous monitoring of customer feedback across multiple social media platforms. Social media posts are
already collected and stored in an Amazon S3 bucket. Amazon Rekognition will extract visual sentiment
indicators from images and videos within the collected posts, and Amazon Kendra will retrieve contextually
relevant posts from a broad corpus of unstructured text stored across the organization.

The analytics group must perform sentiment scoring across all retrieved content and must generate long-term
trend visualizations for leadership teams that track sentiment changes across product categories, geographic
regions, and marketing campaigns. Automated alarms based on predefined sentiment thresholds must also be
configured to support rapid incident response for negative sentiment spikes during critical launch periods.

Which combination of AWS services best meets these requirements?

   a. Run an AWS Glue job when new social media posts are added to the S3 bucket. Use Glue ETL scripts to
       preprocess the text and call an Amazon SageMaker Processing job to compute sentiment scores. Store
       the processed sentiment data in Amazon DynamoDB and use Amazon QuickSight for visualization.
       Configure manual dashboards in QuickSight for analysts to monitor trends.
   b. Trigger an AWS Lambda function whenever S3 receives a new post, and use Amazon Comprehend for
       sentiment detection. Save the analysis results back into S3 and publish the sentiment scores as
       corresponding Amazon CloudWatch metrics. Enable CloudWatch alarms to alert analysts based on
       configured sentiment thresholds automatically.
   c. Configure an S3 event notification to trigger Amazon SQS when new social media posts arrive. Use
       Amazon Comprehend to analyze sentiment directly from the messages in the queue and store the
       results in a separate S3 bucket. Visualize sentiment trends in Amazon QuickSight dashboards and
       schedule periodic reports for trend monitoring.
   d. Create a BlazingText-based sentiment model in Amazon SageMaker AI and expose the model through a
       hosted endpoint. Each time new data arrives in S3, invoke an AWS Lambda function to query this
       endpoint. Capture the sentiment results in an Amazon DynamoDB table and push them to an Amazon
       CloudWatch custom metric for monitoring and alerting.




Explanation:

## Printed page 298

Amazon Comprehend is a fully managed natural language processing service that can automatically derive
sentiment, key phrases, and other linguistic insights from unstructured text. It is designed to handle large
volumes of content and provides out-of-the-box sentiment analysis that requires no model training or
infrastructure management. This makes it suitable for scenarios where organizations must quickly analyze
customer feedback, reviews, social media posts, or support messages at scale.

AWS Lambda is a serverless compute service that runs code automatically in response to events such as S3
object uploads. It removes the need to manage servers or provision compute resources, allowing applications
to react instantly to new data. Lambda is commonly used for event-driven ingestion pipelines where logic must
be executed automatically each time new content arrives.




Amazon CloudWatch provides monitoring, observability, and metric storage for AWS workloads. It collects and
visualizes metrics over time, and CloudWatch Alarms can evaluate those metrics against defined thresholds to
trigger automated responses or notifications. By publishing custom sentiment scores into CloudWatch,

## Printed page 299

organizations gain a centralized platform to visualize long-term trends and react to anomalies or negative
shifts in sentiment.

When these services are combined, they form a fully managed, event-driven sentiment monitoring pipeline:

   1. An S3 event triggers a Lambda function when new posts arrive.
   2. Lambda sends the text to Amazon Comprehend to generate sentiment scores.
   3. The processed results are stored in S3 for long-term analytics.
   4. The sentiment values are published as custom CloudWatch metrics.
   5. CloudWatch Alarms automatically evaluate the metrics and send alerts if thresholds are breached.

Together, this combination supports continuous ingestion, automated analysis, real-time monitoring, and
proactive alerting without requiring infrastructure management. Lambda processes data instantly upon arrival,
Comprehend provides scalable sentiment detection, and CloudWatch delivers ongoing trend visibility and
alarm-driven notifications. This integrated design allows organizations to detect sentiment changes rapidly and
respond to critical spikes, making it well-suited for large-scale monitoring during high-impact events such as
major product launches. It also ensures that sentiment intelligence remains consistently updated as new
customer feedback flows into the system.

Hence, the correct answer is: Trigger an AWS Lambda function whenever S3 receives a new post, and use
Amazon Comprehend for sentiment detection. Save the analysis results back into S3 and publish the
sentiment scores as corresponding Amazon CloudWatch metrics. Enable CloudWatch alarms to alert analysts
based on configured sentiment thresholds automatically.

The option that says: Run an AWS Glue job when new social media posts are added to the S3 bucket. Use
Glue ETL scripts to preprocess the text and call an Amazon SageMaker Processing job to compute sentiment
scores. Store the processed sentiment data in Amazon DynamoDB and use Amazon QuickSight for
visualization. Configure manual dashboards in QuickSight for analysts to monitor trends is incorrect because
this workflow primarily focuses on batch ETL and BI-style reporting rather than real-time sentiment monitoring.
Amazon DynamoDB is optimized for fast key-value lookups and does not support the same level of analytical
querying and trend visualization needed for ongoing sentiment analysis. QuickSight, while effective for
visualizing historical data, lacks built-in alerting or continuous threshold evaluation needed for immediate
sentiment-based notifications. This means the solution would lack the rapid, automated response capability
required for sentiment spikes during high-impact events.

The option that says: Configure an S3 event notification to trigger Amazon SQS when new social media posts
arrive. Use Amazon Comprehend to analyze sentiment directly from the messages in the queue and store the
results in a separate S3 bucket. Visualize sentiment trends in Amazon QuickSight dashboards and schedule
periodic reports for trend monitoring is incorrect because this design only supports asynchronous message
buffering and periodic analytical reporting. Amazon SQS is intended for reliable ingestion and decoupling of

## Printed page 300

workloads, not for real-time monitoring workflows or immediate reaction to sentiment changes. QuickSight
emphasizes business intelligence dashboards and scheduled reports, which means sentiment shifts would be
discovered during review cycles rather than through instantaneous detection. This results in delayed
awareness of negative sentiment spikes, which does not align with the requirement for rapid visibility during
critical launch periods.

The option that says: Create a BlazingText-based sentiment model in Amazon SageMaker AI and expose the
model through a hosted endpoint. Each time new data arrives in S3, invoke an AWS Lambda function to query
this endpoint. Capture the sentiment results in an Amazon DynamoDB table and push them to an Amazon
CloudWatch custom metric for monitoring and alerting is incorrect because this approach simply introduces
unnecessary model-building complexity using SageMaker. Amazon Comprehend already provides built-in
sentiment analysis without requiring training, endpoint hosting, or model maintenance, while BlazingText
demands dataset preparation and tuning that increase operational overhead. Storing results in DynamoDB also
limits analytical flexibility, as it is designed for key-value access patterns rather than trend analysis across
categories or regions.

References:
https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html
https://docs.aws.amazon.com/comprehend/latest/dg/tutorial-reviews-analysis.html
https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html
https://aws.amazon.com/blogs/compute/using-aws-lambda-and-amazon-comprehend-for-sentiment-analysis

Check out these Amazon Comprehend, AWS Lambda, and Amazon CloudWatch Cheat Sheet:
https://tutorialsdojo.com/amazon-comprehend/
https://tutorialsdojo.com/aws-lambda/
https://tutorialsdojo.com/amazon-cloudwatch/



2. A research organization is developing an image classification solution by integrating Amazon Rekognition
with Amazon SageMaker AI. The team uses Rekognition to automatically label thousands of wildlife images
stored in Amazon S3, generating a high-quality annotated dataset. This labeled dataset is then used to train a
supervised learning algorithm in SageMaker AI to classify different species of animals for ecological analysis.

After several training runs, the ML team observes that the model achieves 98% accuracy on the training
dataset but only 76% accuracy on the validation dataset. The data scientists confirm that the dataset is clean,
balanced, and correctly split. There is a suspicion that the model has become too complex and is memorizing
specific image features from the training data instead of learning general patterns.

## Printed page 301

Which of the following should be implemented?

   a. Increase the model complexity by adding more convolutional layers to capture detailed patterns.
   b. Adjust model hyperparameters to introduce stronger regularization and retrain the model to minimize
       overfitting.
   c. Reassign a portion of the training samples to the validation dataset. Adjust the split to 75% for training
       and 25% for validation to achieve a better balance.
   d. Modify the Rekognition labeling configuration to generate fewer image labels for simplicity.

Explanation:

Overfitting is an undesirable behavior in machine learning that occurs when a model performs well on training
data but fails to make accurate predictions on new data. When data scientists build machine learning models,
they initially train the model using a known dataset. Based on this training, the model attempts to predict
outcomes for new datasets. However, an overfit model may provide inaccurate predictions and struggle to
perform well across various types of new data.

Hyperparameters are external configuration variables that data scientists typically use to manage machine
learning model training. Sometimes called model hyperparameters, the hyperparameters are manually set
before training a model. They're different from parameters, which are internal parameters automatically derived
during the learning process and not set by data scientists.

## Printed page 302

Examples of hyperparameters include the number of nodes and layers in a neural network and the number of
branches in a decision tree. Hyperparameters determine key features such as model architecture, learning rate,
and model complexity.

Hyperparameters directly control model structure, function, and performance. Hyperparameter tuning allows
data scientists to tweak model performance for optimal results. This process is essential to machine learning,
and choosing appropriate hyperparameter values is crucial for success.

For example, assume you're using the learning rate of the model as a hyperparameter. If the value is too high,
the model may converge too quickly with suboptimal results. If the rate is too low, training takes too long and
results may not converge. A good and balanced choice of hyperparameters results in accurate models and
excellent model performance.

Hence, the correct answer is: Adjust model hyperparameters to introduce stronger regularization and retrain
the model to minimize overfitting. By adjusting hyperparameters related to regularization and retraining the
model, the data scientists can achieve a better balance between bias and variance.

## Printed page 303

The option that says: Increase the model complexity by adding more convolutional layers to capture detailed
patterns is incorrect because simply increasing model complexity will likely worsen the overfitting problem.
The model is already performing too well on the training data and poorly on the validation data, which suggests
it’s memorizing rather than generalizing. Adding more layers would make the model even more prone to
overfitting.

The option that says: Reassign a portion of the training samples to the validation dataset. Adjust the split to
75% for training and 25% for validation to achieve a better balance is incorrect because the data scientists
have already confirmed that the dataset is correctly split and balanced. Changing the split ratio won’t address
the underlying issue of overfitting caused by model complexity.

The option that says: Modify the Rekognition labeling configuration to generate fewer image labels for
simplicity is incorrect because reducing the number of labels typically oversimplify the classification task and
reduce the model’s ability to learn meaningful distinctions between classes. This doesn’t directly address the
overfitting problem and may degrade model performance.

References:
https://aws.amazon.com/what-is/overfitting/
https://aws.amazon.com/what-is/hyperparameter-tuning/

Check out these AWS Machine Learning and AI Cheat Sheets:
https://tutorialsdojo.com/aws-cheat-sheets-aws-machine-learning-and-ai/