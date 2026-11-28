# Machine Learning Interview Questions

Machine learning questions on models, evaluation and putting models into production, asked in ML engineering and data science interviews.

**33 questions.** Each has a short answer here; the full page on Prepin has two sample answers and what the interviewer is checking. Browse them all on [Machine Learning Interview Questions](https://prepin.ai/questions/topic/machine-learning/).

Practice them out loud with a free AI interviewer: [prepin.ai/ai-mock-interview](https://prepin.ai/ai-mock-interview/)

---

### A Forecasting Model That Didn't Match Reality

I once developed a sales forecasting model that failed to predict actual outcomes due to missing external market factors. After identifying this gap, I added relevant features and switched to a more flexible model, which greatly improved accuracy. This taught me the importance of feature selection and continuous model evaluation.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/forecasting-model-actual-outcomes/)

### A Machine Learning Project and Its Results (Amazon)

I worked on a machine learning project to improve product recommendations using collaborative filtering. My role involved data preprocessing, feature engineering, and model selection. By optimizing the algorithm, we increased recommendation relevance and achieved a 22 percent boost in sales, directly impacting business growth.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/machine-learning-project-results/)

<sub>Asked at: Amazon · Topic: machine learning</sub>

### A Machine Learning Research Topic You Find Interesting

I find generative adversarial networks, or GANs, particularly intriguing. GANs use two neural networks competing against each other to generate realistic data, such as images or audio. Their ability to create convincing synthetic data has huge implications for creativity, data augmentation, and privacy. The original GAN paper by Ian Goodfellow inspired my interest in this field.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/machine-learning-research-topics/)

<sub>Asked at: Microsoft · Topic: machine learning</sub>

### A Time You Deployed an ML Model to Production

I deployed a customer churn prediction model by first validating it offline using cross-validation and performance metrics. For production, I containerized the model with Docker and served it using Flask, integrating it into our API infrastructure. This ensured smooth deployment and scalability while maintaining consistency across environments.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/machine-learning-model-production-integration/)

### Assumptions of Linear Regression and What If They Fail

Linear regression assumes linearity, independence of errors, homoscedasticity, normality of residuals, and no multicollinearity among predictors. If these assumptions are violated, the model may produce biased or inefficient estimates, unreliable predictions, invalid hypothesis tests, and misleading interpretations, which can negatively impact decision-making and analysis.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/linear-regression-assumptions-implications/)

### Batch Processing vs Real-Time Prediction: Examples

Batch processing is ideal for generating monthly sales reports, where data is collected over time and analyzed together. Real-time predictions are essential in online fraud detection, where each transaction must be evaluated instantly to prevent losses. Each approach matches the urgency and resource needs of its scenario.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/batch-processing-vs-real-time-predictions/)

### Batch vs Real-Time Predictions: What's the Difference?

Batch predictions process large datasets at once, typically offline, and are suited for non-urgent tasks. Real-time predictions generate immediate results for incoming data, enabling instant decision-making. The main difference is that batch predictions focus on throughput and scale, while real-time predictions prioritize low latency and responsiveness.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/batch-vs-real-time-predictions/)

### Boosting vs Random Forest: How Do the Trees Differ?

Boosting methods create trees sequentially, where each tree learns from the errors of the previous ones, making the trees dependent on each other. In random forests, trees are built independently and in parallel, with each tree trained on a random subset of data, resulting in uncorrelated trees.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/boosting-vs-random-forests/)

### Create a framework for assessing ad ranking

To assess ad ranking, define KPIs like click-through rate, conversion rate, and relevance. Use machine learning metrics such as precision, recall, and F1-score to evaluate performance. Incorporate A/B testing to compare algorithm versions and monitor bias-variance trade-off to ensure model generalization.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ad-ranking-assessment-framework/)

<sub>Asked at: Meta (Facebook) · Topic: machine learning</sub>

### Create a surveillance system for TikTok

I would design a scalable monitoring system for TikTok using Prometheus and OpenTelemetry for metrics collection, Kafka for real-time data streaming, and the ELK stack for log aggregation. AlertManager would trigger real-time alerts, while Grafana would provide dashboards for visualization and reporting. The system would be resilient to failures.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/surveillance-system-tiktok-machine-learning/)

<sub>Asked at: TikTok · Topic: machine learning</sub>

### Create a system for recommending products

To build a product recommendation system, I would use a hybrid approach combining collaborative filtering and content-based filtering. I would gather user behavior, product metadata, and contextual data, then train models to predict user preferences. Performance would be measured with precision, recall, and A/B testing to ensure recommendations improve over time.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/product-recommendation-system-machine-learning/)

<sub>Asked at: Meta (Facebook), Pinterest · Topic: machine learning</sub>

### Create a tailored news ranking system

I would build a news ranking system using a hybrid approach of collaborative and content-based filtering. Data would come from user interactions and article content, processed with NLP techniques. Algorithms like matrix factorization and gradient boosting could be used. I would evaluate the model with precision, recall, and user engagement metrics.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/tailored-news-ranking-system/)

<sub>Asked at: Meta (Facebook) · Topic: machine learning</sub>

### Describe linear regression to a technical stakeholder

Linear regression is a statistical method that models the relationship between one or more independent variables and a dependent variable using a straight line. It works by finding the best-fit line that minimizes the difference between predicted and actual values. It is widely used for forecasting and understanding variable impacts in technical and business contexts.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/linear-regression-explained-technical/)

### Describe the concept of gradient descent

Gradient descent is an optimization algorithm used in machine learning to minimize a loss function by iteratively updating parameters in the direction of the negative gradient. Variants include batch, stochastic, and mini-batch gradient descent. It is fundamental for efficiently training and tuning machine learning models.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/gradient-descent-concept-machine-learning/)

### Design a Credit Card Fraud Detection Model

I would use a Random Forest or Gradient Boosting model to detect fraudulent transactions, as they handle high-dimensional, non-linear data well. I'd address class imbalance with techniques like SMOTE, perform feature selection, and evaluate using precision, recall, and F1-score to minimize false positives and negatives.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/fraudulent-transaction-forecasting-model/)

### Design a System That Sorts Paper Waste Into Bins

I would design a system using a convolutional neural network to classify waste images and identify paper items. A camera captures images of waste, and the trained model distinguishes paper from other materials. A robotic arm or conveyor then sorts the paper into the correct bin. Regular retraining ensures accuracy as waste types change.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/paper-waste-sorting-system/)

<sub>Asked at: Samsung · Topic: machine learning</sub>

### Design ML Monitoring for a Fantasy Sports App

To monitor drift, I would compare live input data distributions to training data using statistical tests and trigger alerts on significant changes. Performance would be tracked via metrics like accuracy and F1 score on recent predictions. Outliers would be detected using anomaly detection algorithms, while quality would be assessed through user engagement and feedback analytics.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/machine-learning-monitoring-system/)

### Explain how a decision tree splits

A decision tree splits by evaluating all features at a node and selecting the feature and threshold that best separates the data based on a criterion like Gini impurity or information gain. The goal is to maximize purity or minimize impurity in each resulting subset. This process repeats recursively until stopping conditions are met.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/decision-tree-split-explanation/)

### Explain Linear Regression to a Non-Technical Stakeholder

Linear regression is like drawing the best straight line through a set of data points to show the relationship between two things, such as advertising spend and sales. This line helps us predict future outcomes based on past trends. It’s a simple yet powerful way to make informed business decisions from data.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/linear-regression-explained-simply/)

### How Do Random Forests Work? What Is an Ensemble Method?

Random forests work by building multiple decision trees on random subsets of data and features, then combining their predictions by majority vote or averaging. This reduces overfitting and improves accuracy. An ensemble method refers to combining several models to produce a stronger overall model, as in random forests which ensemble decision trees.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/random-forests-ensemble-method-explained/)

### How Do You Keep a Deployed Model Up to Date?

I keep a deployed model up to date by continuously monitoring its performance metrics and setting alerts for drops or data drift. I schedule regular retraining using fresh data and validate new models against the current one before deployment. Automated pipelines help streamline this process for efficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/maintaining-current-machine-learning-models/)

### How Do You Keep Up With Machine Learning Research?

I regularly read leading machine learning journals and blogs, attend webinars, and participate in online communities like Kaggle and StackOverflow. I also subscribe to newsletters and take part in workshops to stay updated on the latest trends and research in the field.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/latest-machine-learning-developments/)

<sub>Asked at: Capital One · Topic: machine learning</sub>

### Is MSE a Good Cost Function for Logistic Regression?

No, Mean Squared Error is not appropriate for logistic regression because it is designed for continuous outputs, not probabilities. Logistic regression predicts probabilities for binary outcomes, so binary cross-entropy is preferred as it provides a convex loss surface and better optimization for classification tasks.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/mean-squared-error-logistic-regression/)

### KNN With k=1: High Variance or High Bias?

Choosing k=1 in K-Nearest Neighbors results in increased variance and decreased bias. The model becomes highly sensitive to noise and outliers, causing it to overfit the training data. This means its predictions can change significantly with small changes in the data, reflecting high variance and low bias.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/knn-k-value-bias-variance/)

### Overfitting vs Underfitting: Which Models Are Prone?

Overfitting occurs when a model is too complex, capturing noise instead of just the underlying pattern, leading to poor generalization. Underfitting happens when a model is too simple to capture the data's complexity. Deep neural networks and complex trees are prone to overfitting, while simple linear models often underfit.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/overfitting-underfitting-machine-learning/)

### Recommend an Avatar Image From User Descriptions

I would use a dual-encoder model with a transformer for user descriptions and a convolutional neural network for images, training both to map into a shared embedding space. At inference, I encode the new description and find the nearest image embedding from the new collection. This approach enables scalable and accurate avatar recommendations.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/image-suggestion-model-user-descriptions/)

<sub>Asked at: SAP · Topic: machine learning</sub>

### Tell Me About a Machine Learning Project (Capital One)

I developed a machine learning model to predict customer churn, using Random Forests and addressing class imbalance with SMOTE. I handled data cleaning, feature engineering, and model evaluation, achieving an AUC-ROC of 0.85. This project improved my skills in both technical modeling and practical problem-solving.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/machine-learning-project-experience/)

<sub>Asked at: Capital One, Google, Netflix, Pinterest · Topic: machine learning</sub>

### Ten Uniform Points on [0,1]: Distribution of the 5th–6th Gap

With ten points uniformly distributed on [0,1], the gap between the 5th and 6th points is a random variable whose expected length is 0.1. The actual distribution of this gap is determined by order statistics and is not uniform, but it has the same expected value as any other consecutive gap.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/uniform-distribution-interval-points/)

<sub>Asked at: Scale AI · Topic: machine learning</sub>

### What Does an AUC of 0.5 Mean?

An AUC of 0.5 means the model cannot distinguish between the classes and performs no better than random guessing. This indicates the classifier has no discriminative power, and its predictions are essentially equivalent to flipping a coin. Such a result suggests the model or features need significant improvement.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/auc-equal-to-0-5-meaning/)

### What Is Entropy in Machine Learning?

Entropy is a measure of uncertainty or randomness in a dataset, originating from information theory. In machine learning, it is commonly used in decision tree algorithms to evaluate the quality of splits by calculating information gain, which is the reduction in entropy after a split, leading to more informative models.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/entropy-in-machine-learning/)

### Which Change Is Most Likely to Cause Overfitting?

Switching from a linear kernel to a Gaussian or RBF kernel in an SVM is most likely to cause overfitting, as it increases the model's flexibility and complexity. This makes the model more prone to fitting noise in the training data, while the other options generally help reduce overfitting.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/overfitting-model-training-data-nodes/)

### Which Metrics Evaluate a Model's Performance?

To evaluate a model's performance, I use metrics like accuracy, precision, recall, and F1 score for classification tasks. For regression models, I consider mean squared error, mean absolute error, and R-squared. The choice of metric depends on the problem context and the importance of different error types.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/model-performance-evaluation-indicators/)

### Working With a Difficult Teammate in a Research Setting

During a machine learning research project, I collaborated with a teammate who was frequently unresponsive and missed deadlines. I initiated a candid conversation to understand his challenges and suggested breaking tasks into smaller steps. This improved his engagement and helped our team meet project goals more efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/collaborating-with-challenging-team-member/)

<sub>Asked at: Capital One · Topic: machine learning</sub>
