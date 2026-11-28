# System Design Interview Questions

System design questions: design a service end to end, from requirements and data model to APIs, scaling and the trade-offs you would defend.

**139 questions.** Each has a short answer here; the full page on Prepin has two sample answers and what the interviewer is checking. Browse them all on [System Design Interview Questions](https://prepin.ai/questions/topic/system-design/).

Practice them out loud with a free AI interviewer: [prepin.ai/ai-mock-interview](https://prepin.ai/ai-mock-interview/)

---

### A System Design Problem You Solved With Machine Learning

I addressed a system design challenge by implementing a machine learning-based recommendation engine using collaborative filtering. This approach analyzed user behavior and preferences to personalize content delivery. The key trade-off was balancing accuracy with scalability, which I managed by optimizing data pipelines and model retraining schedules.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-machine-learning-challenge/)

<sub>Asked at: Capital One · Topic: system design</sub>

### Anticipate user actions following product updates

To anticipate user actions after product updates, analyze pre-update user behavior, define key metrics, and monitor changes post-update. Use data analysis and predictive modeling tools to identify trends and forecast future responses, iterating on your models with new data for accuracy.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/anticipate-user-actions-product-updates/)

### Booking Platform: Upgrade Servers During Peak Traffic

Use load balancing and server redundancy to distribute traffic and maintain availability during upgrades. Implement zero-downtime deployment methods like Blue/Green or Canary deployments to minimize user impact. Autoscaling and cloud solutions can help handle peak loads and further reduce the risk of downtime.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-server-upgrades-downtime/)

### Classify Social Media Posts by Topic

I would design a system that uses NLP techniques like tokenization, lemmatization, and feature extraction with TF-IDF or embeddings, then apply supervised machine learning models such as SVM or deep learning for text and CNNs for images. The system would handle noisy data, support multi-label classification, and continuously improve with new data.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/social-media-posts-categorization/)

### Concept of Design

To design a Notion-like system, I would use a microservices architecture with both SQL and NoSQL databases to handle structured and unstructured data. Scalability and high availability would be achieved through load balancing and data replication. The user interface would be responsive and intuitive, supporting real-time collaboration and secure data storage.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/design-concepts-system-design/)

<sub>Asked at: Notion · Topic: system design</sub>

### Create a "people you might know" feature

I would use a graph-based approach to model users and their connections, leveraging mutual friends and shared attributes to recommend new connections. The system would preprocess and cache suggestions for scalability, use ranking algorithms for relevance, and ensure privacy by respecting user consent and data minimization.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-people-you-might-know/)

### Create a cache controller

I would design a cache controller using a Least Recently Used (LRU) strategy, combining a hash map for fast lookups and a doubly-linked list for efficient updates. This allows constant time reads, writes, and evictions. For scalability, I would consider sharding or distributing the cache across multiple nodes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/cache-controller-system-design/)

<sub>Asked at: Google · Topic: system design</sub>

### Create a chatbot for customer support

To design a customer support chatbot, define its goals, use NLP for intent recognition, and implement a dialogue manager for response selection. Ensure the system can escalate complex queries to humans, log interactions for continual learning, and address security, privacy, and scalability. Monitor effectiveness with metrics like response time and user satisfaction.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/chatbot-customer-support-design/)

### Create a customized news feed

To design a customized news feed, collect user behavior and preference data, then use ranking algorithms or machine learning to prioritize content. Build a scalable backend to handle large data volumes and ensure low latency. The user interface should be intuitive, highlighting both fresh and relevant articles for each user.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/customized-news-feed-design/)

### Create a design for Dropbox

To design Dropbox, I would use a client-server architecture with distributed block storage, a metadata database, and a synchronization service. Files are chunked, deduplicated, and stored across multiple servers. I would ensure consistency with versioning and conflict resolution, and scale using sharding, replication, and caching.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/dropbox-system-design-interview/)

<sub>Asked at: Dropbox, Meta (Facebook) · Topic: system design</sub>

### Create a design for Google Drive

I would design Google Drive using a distributed file system for scalable storage, a metadata database for file and user management, and robust access control for security. Key features include file versioning, efficient search with indexing, in-browser file processing, caching for performance, and end-to-end encryption.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/google-drive-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a design for Netflix

Design Netflix using a microservices architecture with services for user management, streaming, recommendations, and payments. Use CDNs for video delivery, load balancers for traffic distribution, and a mix of SQL and NoSQL databases for data storage. Ensure scalability, reliability, and strong security measures throughout the system.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/netflix-system-design-interview-question/)

<sub>Asked at: Netflix · Topic: system design</sub>

### Create a design for TikTok

To design TikTok, use a microservices architecture with React Native for the frontend, CDNs for video delivery, and cloud storage for uploads. Implement asynchronous transcoding, scalable user authentication, and a machine learning-based recommendation system. Focus on low latency, high availability, and rapid content delivery to optimize user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/design-for-tiktok-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a design for Twitter

I would use a NoSQL database like Cassandra for scalable tweet storage, implement a pub-sub system for real-time tweet distribution, and precompute user timelines with caching for fast reads. Sharding and consistent hashing would ensure scalability, while Elasticsearch would power efficient search. A push notification system would keep users updated.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/twitter-system-design-architecture/)

<sub>Asked at: Twitter · Topic: system design</sub>

### Create a distributed file system

A distributed file system should use a metadata server to track file locations and multiple storage nodes for data blocks. Data replication across nodes ensures fault tolerance, while consensus protocols like Paxos or Raft maintain consistency. Caching and quorum-based reads and writes improve performance and reliability. Scalability is achieved by adding more nodes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/distributed-file-system-design/)

<sub>Asked at: Google · Topic: system design</sub>

### Create a DNS cache

A DNS cache can be designed using an LRU cache implemented with a hashmap and a doubly linked list for O(1) lookups and evictions. Ensure thread safety with read-write locks or sharding. Use TTLs for cache entries to keep data fresh and reduce load on DNS servers, balancing memory and performance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-dns-cache-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a Facebook News Feed layout

Design the Facebook News Feed using a microservices architecture with distributed storage, caching, and real-time updates. Use a ranking algorithm based on user interactions and post popularity to personalize content. Employ load balancing and efficient data retrieval to ensure scalability and performance for millions of users.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/facebook-news-feed-layout-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a feature for live commenting on Facebook

I would implement live commenting using a Pub/Sub model with WebSockets for real-time delivery and low latency. Scalable backend services, distributed caching, and sharded databases support heavy loads. Data consistency is managed with optimistic locking, and security is enforced through input validation and user authentication tokens.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/live-commenting-feature-facebook/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a fitness tracker similar to Nike Training Club

To design a fitness tracker like Nike Training Club, I would create a modular system with a scalable backend, secure user and workout databases, and a responsive frontend. Key features would include personalized workout plans, progress tracking, device integration, and analytics for recommendations. Cloud infrastructure ensures scalability and reliability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/fitness-tracker-system-design/)

<sub>Asked at: Nike · Topic: system design</sub>

### Create a flexible pricing system

I would design a dynamic pricing system that ingests real-time data such as demand, supply, and competitor prices, then uses rule-based or machine learning algorithms to adjust prices. The system would be built on a scalable, distributed architecture with in-memory data stores for low-latency responses and strong consistency guarantees.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/flexible-pricing-system-design/)

### Create a fraud detection system for Stripe

Design a real-time fraud detection system using machine learning models trained on historical transaction data. Use streaming technologies like Kafka or Spark for real-time analysis, and ensure scalability to handle Stripe's transaction volume. Continuously update models with new data to adapt to evolving fraud patterns while maintaining strict data security.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/fraud-detection-system-stripe/)

### Create a Git design

Git is a distributed version control system where each user has a complete repository copy. Its architecture includes a working directory, staging area, and repository. Version control is managed through commits and snapshots, with conflict resolution during merges. Data is stored efficiently as snapshots, not file diffs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/git-design-system-goldman-sachs/)

<sub>Asked at: Goldman Sachs · Topic: system design</sub>

### Create a group messaging application

I would design a group messaging app using a client-server model with WebSockets for real-time communication. Key components are the client, server, and database. I would ensure scalability with load balancers and database sharding, and maintain security with encryption. High availability would be addressed through replication and redundancy.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/group-messaging-app-design/)

<sub>Asked at: Google · Topic: system design</sub>

### Create a job search platform called Design Naukri

To design Design Naukri, I would create separate flows for job seekers and employers, implement job posting and search features, and use a scalable backend with secure data storage. The system would include resume uploads, application tracking, and robust authentication. I would optimize for performance, security, and future scalability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/design-naukri-job-search-platform/)

### Create a Least Recently Used (LRU) cache

To implement an LRU cache, I would use a hashmap for O(1) access and a doubly linked list to track usage order. On each get or put, I move the accessed node to the front. When the cache exceeds capacity, I remove the tail node, ensuring the least recently used item is evicted efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/lru-cache-system-design/)

<sub>Asked at: Microsoft, Peloton, Robinhood, WhatsApp · Topic: system design</sub>

### Create a load balancer

To create a load balancer, I would design a system that distributes incoming traffic across multiple backend servers using algorithms like round robin or least connections. I would implement health checks to ensure requests go only to healthy servers and consider session persistence for stateful applications. This ensures high availability and scalability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-load-balancer-system-design/)

<sub>Asked at: Google · Topic: system design</sub>

### Create a metrics service

Design a metrics service using agents or SDKs for data collection, a time-series database like InfluxDB for efficient storage, and tools like Grafana for analysis and visualization. Ensure scalability and reliability by using message queues for ingestion and aggregation pipelines for processing large data volumes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/metrics-service-system-design/)

<sub>Asked at: Stripe · Topic: system design</sub>

### Create a monitoring system for a thousand web servers

I would deploy lightweight monitoring agents like Prometheus Node Exporter on each server to collect metrics such as CPU, memory, and disk usage. These metrics would be sent to a centralized Prometheus server for storage and analysis, with Grafana providing visualization and alerting. The system would be containerized and orchestrated with Kubernetes for scalability and resilience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/monitoring-system-thousand-web-servers/)

<sub>Asked at: Google · Topic: system design</sub>

### Create a music streaming platform for Facebook

I would design a scalable music streaming service for Facebook by integrating song search, playback, playlist creation, and sharing within the platform. The architecture would use cloud storage, CDNs for efficient streaming, and strong copyright compliance. Personalization and artist-following would enhance user engagement and retention.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/music-streaming-platform-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a PasteBin design

I would design PasteBin using a three-tier architecture: a React or Angular front end, a RESTful API layer with Node.js or Spring Boot, and a MongoDB or PostgreSQL backend. Key features include paste creation, viewing, editing, deletion, syntax highlighting, and robust security with JWT and HTTPS. Scalability is ensured via sharding or horizontal scaling.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/pastebin-system-design-architecture/)

### Create a payment system

Design a payment system using a microservices architecture with secure APIs, integrating with payment gateways such as Stripe or Braintree. Ensure data encryption, tokenization, and HTTPS for security. Support multiple payment methods, implement retry mechanisms, and use cloud-based auto-scaling to handle high transaction volumes efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/payment-system-design-interview/)

<sub>Asked at: Paytm · Topic: system design</sub>

### Create a payment system for Amazon's Kindle

Design a secure, scalable payment system using microservices for user authentication, product catalog management, transaction processing, and fraud detection. Ensure PCI compliance, use encrypted storage and transmission, integrate with multiple payment gateways, and implement robust monitoring and failover mechanisms for reliability and auditability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/payment-system-amazon-kindle/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Create a platform similar to YouTube

To design a platform like YouTube, use a microservices architecture with separate services for video upload, encoding, metadata, recommendations, and search. Store videos in distributed object storage, metadata in a scalable database, and deliver content via CDN. Ensure horizontal scalability, efficient indexing, and robust caching to handle millions of users.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-youtube-alternative/)

<sub>Asked at: The Trade Desk · Topic: system design</sub>

### Create a rate limiting system

A common approach to rate limiting is the Token Bucket algorithm, which allows bursts while controlling average request rate. Alternatively, the Fixed Window or Sliding Window Counter algorithms can be used for stricter limits. Key trade-offs include memory usage, accuracy, and ability to handle distributed systems.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/rate-limiting-system-design/)

<sub>Asked at: Amazon, Google · Topic: system design</sub>

### Create a search engine for podcasts

I would design a podcast search engine with a user-friendly frontend, an application layer handling search logic using techniques like inverted indexing or TF-IDF, and a scalable database for podcast metadata. Key considerations include efficient search, scalability with cloud infrastructure, and a responsive user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-podcast-search-engine/)

### Create a search feature for Airbnb

Design a scalable search system using a microservices architecture, with a user-friendly interface and robust filtering by location, price, and amenities. Use a combination of SQL and NoSQL databases, implement indexing for fast queries, and leverage a load balancer for high traffic.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/airbnb-search-feature-design/)

<sub>Asked at: Airbnb · Topic: system design</sub>

### Create a self-operating recycling bin

Develop a self-operating recycling bin using AI image recognition and sensors to identify and sort waste into dedicated compartments for paper, plastic, glass, and organics. Include error handling for unknown items, user notifications through a mobile app, and smart home integration for seamless user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/self-operating-recycling-bin-design/)

### Create a service for metrics and logging

I would design a distributed, scalable service using a message queue like Kafka for ingestion, stream processing with Spark or Flink, and storage in a time-series database like Prometheus or Elasticsearch. Visualization and querying would be handled by Grafana or Kibana. This architecture ensures high availability, efficient querying, and real-time analytics.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/metrics-logging-service-design/)

<sub>Asked at: Google · Topic: system design</sub>

### Create a simplified version of the Twitter Timeline

Design the Twitter Timeline by separating user, tweet, and timeline services. Use a distributed database for scalability, employ a fan-out-on-write strategy to update follower timelines in real time, and leverage caching for fast reads. Consider data sharding and eventual consistency to handle large-scale, real-time demands efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/simplified-twitter-timeline-design/)

<sub>Asked at: Better.com, Peloton · Topic: system design</sub>

### Create a spam detection system for Pinterest

I would design a scalable spam detection system using a combination of machine learning, NLP, and behavioral analysis. The system would extract features from pins, comments, and user actions, classify them as spam or not, and adapt over time through feedback loops. Trade-offs include balancing detection accuracy with real-time performance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/spam-detection-system-pinterest/)

<sub>Asked at: Pinterest · Topic: system design</sub>

### Create a system for automating comment moderation

I would design a scalable, real-time comment moderation system using NLP and machine learning to classify comments as appropriate or inappropriate. The system would support human review for edge cases, regularly retrain models with new data to adapt to evolving language, and store moderation results in a secure, efficient database.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/automating-comment-moderation-system/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a system for conducting A/B tests

To design an A/B testing system, set up a service that randomly assigns users to control and variant groups, tracks key metrics for each group, and analyzes results using statistical significance tests. Ensure randomization, handle user segmentation, and store experiment data securely to enable reliable decision-making.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ab-testing-system-design/)

<sub>Asked at: Affirm · Topic: system design</sub>

### Create a system for currency exchange

I would design a scalable microservices architecture for currency exchange, with dedicated services for user management, real-time exchange rate retrieval, transaction processing, and notifications. Each service communicates via APIs, and the system uses secure authentication, encrypted data, and caching for performance and security.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/currency-exchange-system-design/)

<sub>Asked at: TikTok · Topic: system design</sub>

### Create a system for detecting shapes

A robust shape detection system consists of four main stages: image acquisition, pre-processing, feature extraction, and shape recognition. Each stage can use traditional image processing techniques or machine learning, depending on complexity. The modular design allows for flexibility and scalability as requirements evolve.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/shape-detection-system-design/)

### Create a system for interacting with a bank

Design a secure, scalable system using microservices architecture with dedicated services for authentication, transactions, and user communication. Use HTTPS and JWT for secure interfaces, encrypt sensitive data, and ensure ACID compliance for transactions. Incorporate two-factor authentication and robust monitoring for privacy and reliability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/bank-interaction-system-design/)

<sub>Asked at: Capital One · Topic: system design</sub>

### Create a system for managing a parking lot

I would design a modular system using classes for ParkingLot, ParkingSpot, and Vehicle, supporting multiple vehicle types and scalable capacity. The system would efficiently allocate spots, handle entry and exit, and integrate a payment module for flexible fee calculation. Key trade-offs include balancing search efficiency with system complexity.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/parking-lot-management-system-design/)

<sub>Asked at: Amazon, Google · Topic: system design</sub>

### Create a system for recognizing visual landmarks

Design a visual landmark recognition system using deep convolutional neural networks for feature extraction and classification. Store landmark data and metadata in a scalable NoSQL database. Ensure modular architecture for scalability, implement secure data handling, and provide a user-friendly interface for image uploads and results display.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/visual-landmark-recognition-system/)

<sub>Asked at: Google · Topic: system design</sub>

### Create a Tiny URL

A scalable TinyURL service can use a random 6-7 character alphanumeric string as the short URL key, storing mappings in a key-value store like Redis. The system should expose RESTful APIs for URL creation and redirection. This approach balances uniqueness, scalability, and speed, while minimizing collision risk with sufficient key length.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/tiny-url-system-design-amazon/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Create a type-ahead search feature for Netflix

Implement type-ahead search for Netflix using Elasticsearch or Trie for fast prefix matching, combined with user history and collaborative filtering for personalized suggestions. Use caching for frequent queries and load balancing for scalability. Ensure low latency and high availability to optimize user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/type-ahead-search-feature-netflix/)

### Create a typeahead suggestion box for a search engine

Design the typeahead suggestion box with a responsive frontend input that sends debounced API requests to a backend service. Use efficient data structures like Trie for fast prefix matching, and rank suggestions by relevance or popularity. Ensure scalability to handle high concurrency and optimize for low latency in returning suggestions.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/typeahead-suggestion-box-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a vending machine

To design a vending machine, use object-oriented principles by defining classes like Product, Inventory, PaymentProcessor, and VendingMachine. Each class manages specific responsibilities such as product details, inventory tracking, payment processing, and user interaction. Ensure robust error handling for scenarios like insufficient funds, out-of-stock items, and machine failures.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/vending-machine-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create a visual search feature for Pinterest

I would design a visual search feature using a convolutional neural network to extract image features and store them as vectors. For searching, I’d use approximate nearest neighbor algorithms for fast similarity matching. The system would be distributed for scalability and improved by leveraging user feedback for continuous learning.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/visual-search-feature-pinterest/)

### Create a web scraper

To create a web scraper, design components for URL management, HTTP fetching, HTML parsing, and data storage. Use a queue for URLs, avoid duplicates, respect robots.txt, and extract new links for further crawling. Ensure efficient resource usage and scalability while following ethical guidelines.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-web-scraper-system-design/)

<sub>Asked at: Meta (Facebook), Google · Topic: system design</sub>

### Create an API to search within a folder

Design a RESTful API with a GET endpoint that accepts folder path and search keyword as query parameters. The API searches files and subfolders recursively, returning matching file names and paths in JSON. Ensure case-insensitive search and handle errors with appropriate status codes. Consider performance for large directories.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/api-search-folder-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create an Applicant Tracking System (ATS)

I would design an ATS using a microservices architecture, with dedicated services for job postings, resume parsing, applicant management, communication, and interview scheduling. The system would use a scalable database for fast retrieval and support real-time updates for HR and candidates. Reliability and scalability would be core design goals.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/applicant-tracking-system-design/)

<sub>Asked at: Apple · Topic: system design</sub>

### Create an auto-complete feature

I would use a Trie data structure to store the dictionary, enabling fast prefix searches for auto-complete. To rank suggestions, I would maintain frequency counts at each node and return the most common completions. For misspellings, I would use edit distance algorithms to suggest corrections. Real-time updates can be handled by dynamically updating the Trie.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/auto-complete-feature-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create an autocomplete feature for iMessage

I would use a Trie data structure for efficient prefix-based word suggestions as the user types, combined with an n-gram language model to predict contextually relevant next words. Suggestions would be displayed in a dropdown, and the system would learn new or rare words from user input to improve over time.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/autocomplete-feature-imessage-design/)

### Create an image classification system

To create an image classification system, I would use a convolutional neural network, leveraging pre-trained models like ResNet for transfer learning. The workflow includes collecting and labeling data, splitting it into training, validation, and test sets, training the model, tuning hyperparameters, and evaluating performance with accuracy and F1 score.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/image-classification-system-design/)

### Create an Instagram design

To design Instagram, I would use a microservices architecture with dedicated services for users, posts, feeds, and messaging. Media files would be stored in object storage like Amazon S3, while metadata would go into a NoSQL database. Feed generation would leverage caching with Redis, and Elasticsearch would power search functionality.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/instagram-design-system-interview/)

<sub>Asked at: Meta (Facebook), Instagram · Topic: system design</sub>

### Create an LCU cache design

Implement an LRU cache using a hash map for fast key access and a doubly linked list to maintain usage order. Both get and put operations achieve O(1) time by updating these structures. This design efficiently evicts the least recently used items while keeping access to recent data fast.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/lcu-cache-design-system/)

<sub>Asked at: WhatsApp · Topic: system design</sub>

### Create an online shopping website

I would design the online shopping website using a microservices architecture with dedicated services for user management, product catalog, orders, payments, and reviews. This approach allows scalability and independent deployment. For data, I would use a mix of relational and NoSQL databases, and ensure secure, responsive user experiences.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/online-shopping-website-design/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Create APIs for commenting on Facebook Live

Design RESTful APIs for Facebook Live comments, including endpoints to create, fetch (with pagination), update, and delete comments. Ensure only comment owners can edit or delete their comments. Handle real-time updates using WebSockets and address scalability for high comment volume during live streams.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/facebook-live-commenting-api/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create Facebook Messenger

To design Facebook Messenger, I would define the core features like real-time messaging, group chats, and media sharing. I would use a microservices architecture with WebSocket for instant communication, a distributed database for scalability, and caching for performance. Security, reliability, and scalability would be addressed through encryption, replication, and load balancing.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-create-facebook-messenger/)

<sub>Asked at: Meta (Facebook), Microsoft · Topic: system design</sub>

### Create Prime Video

To design Prime Video, use a microservices architecture with AWS S3 for storage, Cloudfront CDN for content delivery, and adaptive bitrate streaming via HLS. Ensure scalability with load balancers and auto-scaling, and use RDS for user data. Prioritize low latency, high availability, and secure payment integration.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-create-prime-video/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Create Spotify's Discover Weekly playlist

To create Spotify's Discover Weekly playlist, I would use a hybrid recommendation system combining collaborative and content-based filtering. User listening data is analyzed to build profiles and find similar users, while track metadata helps suggest new songs. Scalability is addressed with distributed processing, and user privacy is ensured through data anonymization and consent.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/spotify-discover-weekly-playlist-design/)

### Create the "For You" page for TikTok

To design TikTok's For You page, I would build a scalable recommendation system using a hybrid of collaborative and content-based filtering, leveraging user behavior data and video metadata. The system must support real-time processing, utilize distributed storage, and include A/B testing for continuous improvement.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/for-you-page-system-design-tiktok/)

<sub>Asked at: TikTok · Topic: system design</sub>

### Create the API for Twitter

I would design a RESTful API for Twitter with endpoints for user management, tweeting, following, and feed retrieval. Responses would use JSON, and OAuth 2.0 would handle authentication. The system must be scalable, support rate limiting, and ensure data consistency to handle Twitter's large user base and traffic.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/twitter-api-system-design/)

<sub>Asked at: Twitter · Topic: system design</sub>

### Create the layout for Instagram's Explore section

Design Instagram's Explore section using a scalable microservices architecture with content aggregation, personalized recommendations via machine learning, distributed caching for performance, and real-time updates using push technologies. Ensure the system efficiently handles billions of users and adapts content based on user behavior.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/instagram-explore-section-layout/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Create the layout for Reddit's homepage

I would design Reddit's homepage using a microservices architecture for scalability, with separate services for posts, comments, users, and votes. Use a relational database for core data, Redis for caching, and a CDN for static content. Elasticsearch would power search, and the UI would show a personalized, fast-loading feed.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/reddit-homepage-layout-design/)

### Create Uber

To design Uber, break the system into core components: user interface for riders and drivers, backend services for ride matching and payments, a scalable geolocation service, and a secure database for user and trip data. Prioritize scalability, real-time processing, and security throughout your architecture.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-uber-system-design/)

<sub>Asked at: Uber · Topic: system design</sub>

### Create Uber Eats

To design Uber Eats, I would use a microservices architecture with services for users, orders, restaurants, and delivery. Data would be stored in both SQL and NoSQL databases for transactions and real-time tracking. I would implement REST APIs, load balancing, and push notifications for scalability and responsiveness.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-uber-eats/)

<sub>Asked at: Meta (Facebook), Microsoft · Topic: system design</sub>

### Create YouTube

To design YouTube, I would use a microservices architecture with scalable video storage, CDN for efficient streaming, and a robust search engine. Key components include video upload and processing, metadata indexing, recommendation algorithms, and a commenting system. Scalability, fault tolerance, and data consistency are essential.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-youtube-system-design/)

<sub>Asked at: Wealthfront · Topic: system design</sub>

### Create YouTube Search

To design YouTube Search, use an inverted index distributed across multiple servers for efficient keyword-based video retrieval. Implement ranking algorithms that consider relevance, engagement metrics, and personalization. Ensure the system is highly scalable, reliable, and responsive to real-time queries. Caching popular queries further optimizes performance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/youtube-search-system-design/)

### Design a Chessboard and a Netflix Recommendation System

For the chessboard, use object-oriented design with classes for Board, Piece (with subclasses for each type), and Player, ensuring clear responsibilities and movement logic. For the Netflix recommendation system, implement a hybrid approach combining collaborative filtering and content-based methods, leveraging distributed processing for scalability and real-time recommendations.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-chessboard-netflix-recommendation/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Design a Complete User Onboarding Experience for an App

I would create a user onboarding experience by first identifying user personas, then designing a clear app introduction, streamlined registration, and contextual permission requests. I’d include interactive tutorials, personalization, feedback mechanisms, analytics for improvement, and robust error handling to ensure a seamless, scalable onboarding process.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/user-onboarding-experience-app/)

<sub>Asked at: LinkedIn · Topic: system design</sub>

### Design a Distributed Task Scheduler

Implement a distributed task scheduler with a central job queue, a scheduler for assigning tasks, and worker nodes for execution. Use a message broker like Kafka for scalability. Ensure fault tolerance by detecting node failures and reassigning tasks. Support job prioritization, dependencies, and real-time job status monitoring.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/distributed-task-scheduling-system/)

<sub>Asked at: DoorDash · Topic: system design</sub>

### Design a Parking Lot Booking and Payment System

Design a parking lot booking and payment system with a user-friendly front-end for reservations and payments, a secure API for processing requests, and a robust back-end database to manage spot availability, user data, and transactions. Ensure atomicity for booking and payment, handle concurrency, and provide real-time updates.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/booking-payment-system-parking-facility/)

<sub>Asked at: Amazon, AtoB · Topic: system design</sub>

### Design a Product Ranking System for Amazon

Design a scalable product ranking system for Amazon using a weighted algorithm that combines sales velocity, customer ratings, query relevance, and personalization. Update rankings frequently and handle new products by leveraging category trends and seller reputation. Ensure efficient computation for millions of products and user queries.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ranking-system-amazon-products/)

### Design a Pseudo-Random Number Generator

I would design a PRNG by first defining requirements for randomness, period, and efficiency. I would consider using a linear congruential generator for simplicity or a Mersenne Twister for higher quality randomness. The design would include seed initialization, a deterministic algorithm, and thorough testing for uniformity and repeatability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/pseudo-random-number-generator-approach/)

<sub>Asked at: Workday · Topic: system design</sub>

### Design a Rate Limiter for a Microservices API

A scalable rate limiter for a microservices API can use the Token Bucket or Leaky Bucket algorithm, with a centralized data store like Redis to synchronize limits across nodes. This design supports different rate limits per user or endpoint and prevents abuse, ensuring fair access and system stability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/rate-limiting-microservices-api/)

<sub>Asked at: DocuSign · Topic: system design</sub>

### Design a Relational Schema for a Calendar App

I would design tables for users, events, and reminders, linking them via foreign keys. Events would include fields for time, location, recurrence, and time zone. For recurring events, a separate recurrence table would capture rules. This schema supports efficient queries and maintains data integrity for a scalable calendar application.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/relational-schema-calendar-application/)

<sub>Asked at: Better.com · Topic: system design</sub>

### Design a Smart Electric Meter System for Apartments

I would design a microservices-based system with separate dashboards for tenants and owners. Each tenant sees detailed hourly to yearly usage for their unit, while the owner gets aggregated data by floor and for the whole building. I’d use a time-series database for efficient storage and retrieval, ensuring scalability and reliability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/smart-electric-meter-software-design/)

<sub>Asked at: Capital One · Topic: system design</sub>

### Design a System for X-Ray Upload and ML Diagnosis

I would design a system with a secure web interface for doctors to upload X-ray images, store them in scalable cloud storage, and forward them to a pre-trained machine learning model for analysis. The ML model generates a preliminary diagnosis, which is then returned to the doctor through the interface. Security, scalability, and accuracy are key priorities.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/mini-system-design-doctor-xray-diagnosis/)

<sub>Asked at: Google · Topic: system design</sub>

### Design a System That Tracks Song Listening History

I would design a system where each user's listening session is tracked with unique user and session IDs. When a song plays, a timer records listening duration, and if it exceeds 30 seconds, the event is logged to a database. Data is stored with user, session, song, and duration fields, and made available for analytics.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-music-listening-tracking/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Design a System to Rate Duolingo Exam Difficulty

To rate Duolingo exam difficulty, use adaptive algorithms that adjust question levels based on user responses. Challenges include accurately assessing all language skills online, handling diverse accents and backgrounds, and ensuring fairness. The system must balance precision, scalability, and a smooth user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/duolingo-language-exam-challenge-level/)

### Design a Voting System for the University of Washington

Implement a web-based voting system with secure authentication using university credentials, ensuring each student can vote only once. Store votes in an encrypted, anonymized database for privacy and integrity. Use a scalable backend to handle large student populations and provide real-time, transparent result displays for usability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/university-electoral-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Design a Warehouse Device for Temperature and Distancing

I would design an IoT-based system with wearable temperature sensors and proximity detectors for each employee, transmitting real-time data to a central server. The system would use anomaly detection to flag high temperatures or social distancing violations and alert supervisors. Privacy is ensured by anonymizing device data and restricting access. The design is scalable for different warehouse sizes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-temperature-monitoring/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Design an Amazon Price Tracker Like CamelCamelCamel

I would design a scalable system with a price data collection service, a database for storing product and price history, and a notification engine for alerts. Efficient product tracking and user management are key. I’d use caching and horizontal scaling to handle high traffic and ensure timely price drop notifications.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/amazon-price-tracking-tool-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Design Compensation for Data Labeling Teams

I would design a tiered compensation framework based on task complexity, required skills, and market rates. This ensures fairness, competitiveness, and motivation. I’d also include performance-based incentives and regularly review the structure for scalability and cost-effectiveness as project needs evolve.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/compensation-framework-data-labeling/)

<sub>Asked at: Scale AI · Topic: system design</sub>

### Design Google Street View With 1,000 Cars

Design a scalable system using 1,000 camera-equipped vehicles for global coverage, leveraging optimized routing, distributed data processing, and storage. Implement real-time data uploads, image stitching, and a user-friendly interface for exploring mapped addresses. Prioritize efficiency, reliability, and data consistency across the platform.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/google-street-view-system-design/)

<sub>Asked at: Google · Topic: system design</sub>

### Design Image Upload and Tagging for a Travel Site

Use scalable cloud storage like AWS S3 for image uploads, with automatic compression and thumbnail generation. Store tags in a NoSQL database, linking each image to multiple tags. Support both user-defined and AI-generated tags. Ensure secure access, efficient search with indexing, and design for scalability and reliability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/image-upload-tagging-service/)

<sub>Asked at: Google · Topic: system design</sub>

### Design of a system for detecting fake news

I would design a scalable system using NLP for text preprocessing and feature extraction, then apply machine learning models like SVM or neural networks for classification. The system would include automated data ingestion, continuous model retraining with new data, and human review for edge cases to ensure accuracy and adaptability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/fake-news-detection-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Design Online Chess for 100 Million Monthly Users

To design an online chess game for 100 million monthly users, use a microservices architecture with scalable backend services, real-time WebSocket communication, and a reliable NoSQL or relational database for game state. Employ load balancing, caching, and auto-scaling to ensure performance and dependability at scale.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-online-chess-game/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Design Online Multiplayer Tic-Tac-Toe

Design a client-server architecture using WebSockets for real-time updates, with a game server managing sessions, moves, and win conditions. Use a 3x3 matrix for the board and a database for persistence. Focus on scalability, low latency, and reliable session management to handle many concurrent users.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/remote-tic-tac-toe-game-design/)

<sub>Asked at: Twitter · Topic: system design</sub>

### Design the Architecture for Peloton Class Leaderboards

A robust architecture for Peloton class rankings would use microservices to handle participation, interactions, and ratings, with event sourcing to track user activity. CQRS separates read and write operations for scalability. A ranking algorithm aggregates data from these services to update leaderboards efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/peloton-class-rankings-architecture/)

<sub>Asked at: Peloton · Topic: system design</sub>

### Design the Backend for Facebook's Download Your Data

Implement Facebook's Download Your Data backend using background jobs that authenticate requests, aggregate user data from distributed systems, format and compress files, and deliver secure, expiring download links. Focus on scalability, privacy, and efficient data retrieval to handle high demand and large data volumes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/backend-facebook-data-download/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Design YouTube and Its Caching Layer

To design YouTube, use a microservices architecture with separate services for video storage, metadata, user management, and comments. For the caching layer, implement Redis or Memcached to store frequently accessed video metadata and popular video segments, using an LRU or popularity-based eviction policy to optimize performance and scalability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/youtube-design-caching-layer/)

<sub>Asked at: Snowflake · Topic: system design</sub>

### Designing the system: WhatsApp

To design WhatsApp, use a microservices architecture with services for user management, messaging, media, notifications, and calls. Employ WebSockets or MQTT for real-time messaging, NoSQL databases for message storage, and CDN for media. Focus on scalability, reliability, and low-latency delivery to handle millions of users efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-whatsapp-meta/)

<sub>Asked at: Meta (Facebook), WhatsApp · Topic: system design</sub>

### Determine the best timing for advertisements on Hulu

Analyze Hulu's user viewing data to identify peak hours, such as evenings and weekends, and segment by demographics and geography. Use A/B testing to measure ad effectiveness at different times, refining placements based on engagement and revenue metrics. Continuously adapt the schedule as viewer patterns evolve.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/best-timing-hulu-advertisements/)

### Develop a solution for the realm of online education

Design a scalable online education platform using a microservices architecture, with dedicated interfaces for students and instructors, a robust content management system, interactive tools like quizzes and forums, analytics for tracking progress, and strong security measures to protect user data. Prioritize usability, performance, and global accessibility.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/online-education-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Draw a System Diagram for One of Your Programs

I would draw a high-level system diagram showing the main components, such as frontend, backend, and database, and their interactions. I would explain why I chose technologies like React for the frontend and PostgreSQL for the database, focusing on scalability and reliability. I’d discuss trade-offs, such as balancing performance with maintainability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-program-diagram-components/)

<sub>Asked at: Booking.com · Topic: system design</sub>

### Eliminate duplicate schools on Facebook

To eliminate duplicate schools on Facebook, I would use fuzzy string matching and key attribute comparison, such as address and contact info, to identify duplicates. Then, I would merge or flag them for user validation, ensuring data integrity. Preventing future duplicates requires improved input validation and a user-friendly search interface.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/eliminate-duplicate-schools-facebook/)

### Gmail: Two Users Claim the Same Username at Once

Gmail uses atomic operations and distributed locking to ensure username uniqueness during simultaneous registration attempts. Only the first successful request secures the username, while others receive a conflict response. This approach guarantees consistency and prevents duplicate accounts across distributed systems, even when users are in different countries.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/gmail-username-conflict-resolution/)

<sub>Asked at: Google · Topic: system design</sub>

### How Do VMs in Different Regions Communicate?

To allow VMs in different regions to communicate, set up secure network connectivity like VPC peering or VPN, configure firewall rules, and ensure routable IPs. Data will traverse several network hops, including regional routers and inter-region backbones, depending on the cloud provider's network design.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/virtual-machine-region-communication-steps/)

<sub>Asked at: ADT · Topic: system design</sub>

### How Long to Send a Signal From One Computer to All Others?

The duration to transmit a signal from one computer to all others depends on network topology, bandwidth, data size, and latency. In an ideal peer-to-peer network, the time is roughly data size divided by bandwidth. In a star topology, add propagation delay. Always clarify assumptions and network setup.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/signal-transmission-duration-computers/)

<sub>Asked at: Coinbase, Intuit · Topic: system design</sub>

### How to Run an API Migration That Needs Customer Work

To run an API migration that requires customer development, start with clear, early communication about timelines and required changes. Provide detailed migration guides, code samples, and support channels. Offer a transition period with backward compatibility, and gather feedback to address issues quickly, ensuring minimal disruption to customer operations.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/api-migration-process-development/)

<sub>Asked at: Amazon · Topic: system design</sub>

### How Would You Design an AI Data Product?

To design an AI data product, I would clarify objectives, source and preprocess data, select and train suitable models, and evaluate with relevant metrics. I would plan for scalable deployment, continuous monitoring, and regular updates to ensure the product remains accurate and aligned with business needs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ai-data-product-design-approach/)

<sub>Asked at: LinkedIn · Topic: system design</sub>

### Identify the language of a given text input

To build a language detection system, preprocess the text by normalizing and tokenizing it, then use an algorithm like Naive Bayes or a character-based N-gram model to classify the language. Train the model on a large multilingual dataset and evaluate its accuracy using a test set, refining as needed.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/language-identification-text-input/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Improve a System Using Recommendations, NLP or Vision

I would enhance the system by integrating a hybrid recommendation engine that combines collaborative filtering and content-based methods. This approach personalizes user experience, increases engagement, and scales efficiently with user growth. Additionally, I would monitor model performance and retrain periodically to adapt to changing user preferences.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/enhancing-systems-nlp-computer-vision/)

<sub>Asked at: Google · Topic: system design</sub>

### In what way does Alexa handle voice commands?

Alexa handles voice commands by detecting the wake word locally, then sending the audio to the Alexa Voice Service in the cloud. There, automatic speech recognition and natural language understanding interpret the command, execute the requested action, and send a response back to the device.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/alexa-voice-command-handling/)

<sub>Asked at: Amazon · Topic: system design</sub>

### Inquiries from Exponent Bank

Designing a banking system for Exponent Bank involves modeling users, accounts, transactions, and staff roles. Key considerations include secure account management, transaction processing with concurrency control, audit trails, and role-based permissions. Scalability, data consistency, and regulatory compliance are critical for a robust solution.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/inquiries-exponent-bank-system-design/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Let Advertisers Measure a Social Video Ad's Performance

I would use social media platform APIs to collect key video ad metrics like views, watch time, engagement, and click-through rates. This data would be processed and displayed on a client-facing dashboard with clear visualizations, enabling easy assessment of ad performance and actionable insights.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/video-performance-assessment-methods/)

<sub>Asked at: Meta (Facebook) · Topic: system design</sub>

### Limit the visibility of restricted items on eBay

I would design a multi-layered filter using keyword detection, product categorization, and image recognition to identify restricted items. Listings flagged by these methods are automatically blocked or sent for manual review. The system includes an admin interface to update restricted items as regulations change, ensuring ongoing compliance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/limit-visibility-restricted-items-ebay/)

### Predict Stock Trends From Reddit Comments

To predict stock trends from Reddit comments, I would collect relevant subreddit data, preprocess it using NLP techniques for sentiment analysis, and align it with stock price movements. I’d train a sequential model like LSTM or a transformer to forecast trends, evaluate performance with regression metrics, and ensure scalability for large data volumes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/machine-learning-stock-trend-prediction/)

<sub>Asked at: JP Morgan Chase · Topic: system design</sub>

### Show Jobs in a User's City Based on Search History

To show job listings in a user's city based on their search history, store recent search queries linked to user profiles and determine location via IP or device geolocation. Use a recommendation engine to filter jobs by both city and relevant keywords, and present results with a user-friendly, filterable interface.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/job-listings-same-city-user-history/)

<sub>Asked at: LinkedIn · Topic: system design</sub>

### Suggest comparable artists on Spotify

I would design a system using collaborative filtering and content-based analysis. The system collects user listening data and artist metadata, analyzes patterns, and uses algorithms like matrix factorization and audio feature extraction to recommend similar artists. This approach balances scalability and personalization for effective recommendations.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/comparable-artists-spotify/)

### Suggest comparable items available on Amazon

I would design a hybrid recommendation system using collaborative filtering and content-based filtering to suggest comparable items. Precompute item similarities using user behavior and product attributes, store them in a scalable NoSQL database, and personalize results based on recent user activity. This approach ensures both accuracy and fast retrieval at scale.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/comparable-items-amazon-system-design/)

### Suggest comparable properties for sale on Zillow

Use a similarity-based algorithm that compares features like location, price, size, and amenities to suggest comparable homes for sale. Prioritize results by relevance to the user's selected property. Incorporate user feedback to refine recommendations and handle mismatches, improving accuracy over time.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/comparable-properties-zillow/)

### Suggest comparable properties on Airbnb

I would engineer features like location, price, property type, amenities, and ratings, then use a k-nearest neighbors or deep learning model to find similar listings. Model effectiveness would be validated using A/B testing and metrics like precision and recall to ensure relevant recommendations.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/airbnb-comparable-properties-suggestions/)

### Suggest dining options using Google Maps

Implement a user-friendly submission interface for restaurant suggestions, storing reviews and ratings in a scalable database. Use collaborative filtering or content-based recommendation algorithms to present tailored dining options to users, ensuring low latency and high reliability as user volume grows.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/dining-options-google-maps/)

### Suggest popular topics on the News app

To suggest popular topics on a News app, I would track user engagement and article publication trends in real time. I would use machine learning to personalize recommendations based on user behavior and interests. The system would be designed for scalability using distributed processing. Effectiveness would be measured via metrics like click-through and engagement rates.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/popular-topics-news-app/)

### Suggest related videos on YouTube

A robust YouTube video recommendation system combines content-based filtering using video metadata with collaborative filtering based on user behavior. This hybrid approach leverages both video similarities and user interactions to generate relevant suggestions, while techniques like matrix factorization and caching ensure scalability and efficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/related-youtube-videos-system-design/)

### System Architecture: AirTag system

The AirTag system consists of the AirTag device, a mobile app, and a backend server. The AirTag broadcasts encrypted IDs via Bluetooth, the app registers and tracks AirTags, and the backend processes location data and status. Security and privacy are ensured with encryption, authentication, and data anonymization.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/airtag-system-architecture-design/)

<sub>Asked at: Amazon · Topic: system design</sub>

### System architecture: communication platform

I would design a scalable messaging platform using a client-server model, WebSockets for real-time communication, and a NoSQL database like Cassandra for storing messages. High availability is achieved with load balancers and microservices. Security is ensured with end-to-end encryption and strong user authentication.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-architecture-communication-platform/)

<sub>Asked at: Apple, Workday · Topic: system design</sub>

### System Architecture: Slack

To design a Slack-like system, use a microservices architecture with services for users, messaging, channels, and notifications. Employ WebSockets for real-time messaging, a distributed database for scalability, and strong encryption for security. Ensure high availability with auto-scaling and robust failover strategies.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-architecture-slack-interview/)

<sub>Asked at: Slack · Topic: system design</sub>

### System architecture: timer

I would design a timer system with a scalable backend, using a distributed database to persist timer states, and a scheduler to trigger events. Timers would be partitioned across servers for horizontal scaling, and failures would be handled by reassigning tasks. APIs would allow clients to create, update, and delete timers efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-architecture-timer-design/)

<sub>Asked at: Google · Topic: system design</sub>

### System Design Forum

Design the discussion board with core entities like users, posts, comments, and topics. Use a relational or NoSQL database for storage, implement real-time updates with websockets, and ensure scalability via sharding or partitioning. Secure user data with encryption and access controls, and enable efficient search with indexing.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-forum/)

### System Design: A Peloton Device With Alexa

To design a Peloton device with Alexa, integrate IoT sensors, an Alexa Skills Kit for custom voice commands, and APIs for user authentication, workout stats, and device control. The architecture consists of the Peloton hardware, Alexa voice processing, cloud services for data storage and analytics, and secure communication between components.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/peloton-alexa-system-design/)

<sub>Asked at: Amazon · Topic: system design</sub>

### System Design: Build the Google Play Store

To build a Google Play Store, I’d use a relational database like PostgreSQL for structured data such as users, apps, and transactions, ensuring consistency and integrity. For reviews and ratings, I’d use a NoSQL database like MongoDB for scalability and flexible schema. This hybrid approach optimizes performance and scalability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-google-play-store/)

<sub>Asked at: Walmart Labs · Topic: system design</sub>

### System Design: Sentence Completion Suggestions

I would design a sentence completion suggestion system using deep learning language models like LSTM or Transformer architectures, trained on large, diverse text corpora. The system would tokenize input, predict probable continuations, and return ranked suggestions in real time via an API. Key challenges include latency, scalability, and multilingual support.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-sentence-completion/)

<sub>Asked at: Google · Topic: system design</sub>

### System Design: Track Ship Locations From Sparse Data

I would preprocess the irregular ship location data using interpolation, then model each ship's typical route with clustering or time-series analysis. Deviations are detected by comparing new positions to the learned route and triggering alerts if a ship strays beyond a set threshold. This balances accuracy with real-time detection.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-ship-path-detection/)

<sub>Asked at: SAP · Topic: system design</sub>

### Technical Architecture for a Mobile Alarm Clock App

A solid technical architecture for a mobile alarm clock app includes a user-friendly UI, alarm scheduling and management, persistent storage with SQLite, and a reliable notification system. The design must ensure alarms work in all app states and support customizable features like snooze, tones, and recurring alarms.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/mobile-alarm-clock-architecture/)

<sub>Asked at: Accenture · Topic: system design</sub>

### What approach would you take to create TinyURL?

To create TinyURL, I would use base62 encoding to generate a unique short key for each long URL and store the mapping in a scalable key-value database. For scalability and performance, I would implement caching for frequent lookups and use load balancers to distribute incoming requests efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-tinyurl-approach/)

<sub>Asked at: Google, Plaid · Topic: system design</sub>

### What approach would you take to design chess.com?

I would design chess.com using a scalable microservices architecture with real-time communication via WebSockets, robust matchmaking algorithms, and secure user authentication. The system would leverage cloud infrastructure for scalability, use both relational and NoSQL databases, and include anti-cheat measures to ensure fair play.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/system-design-chess-website/)

<sub>Asked at: Meta (Facebook), Panorama Education · Topic: system design</sub>

### What are the benefits of using a message queue?

Message queues enable asynchronous communication between system components, improving scalability and reliability. They decouple services, buffer requests during high load, and provide fault tolerance by ensuring messages are not lost if a service is unavailable. This makes them ideal for distributed systems with variable workloads.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/benefits-of-message-queue/)

<sub>Asked at: Apple · Topic: system design</sub>

### What changes would you make to enhance Unilever's API?

I would enhance Unilever's API by improving its documentation with interactive tools like Swagger and introducing robust versioning to ensure backward compatibility. Additionally, implementing stricter security protocols such as OAuth 2.0 and rate limiting would protect sensitive data while maintaining performance and scalability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/unilever-api-enhancements-system-design/)

<sub>Asked at: Unilever · Topic: system design</sub>

### What Happens When You Open a Bitly URL?

When you open a Bitly URL, your browser first resolves the Bitly domain through DNS, then sends an HTTP request to Bitly. Bitly's server looks up the short code in its database and responds with an HTTP 301 redirect to the original long URL. Your browser then loads the destination page.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/bitly-url-background-process/)

<sub>Asked at: LinkedIn · Topic: system design</sub>

### What Happens When You Type google.com in a Browser?

When you access https://google.com, your browser performs a DNS lookup to resolve the domain to an IP address, establishes a secure TCP connection using TLS, sends an HTTP request, and receives the webpage data. The browser then parses and renders the HTML, CSS, and JavaScript to display the page.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/accessing-google-web-browser-process/)

### What is the meaning of MTBF, and why is it important?

MTBF stands for Mean Time Between Failures and measures the average time a system operates before failing. It is important in system design because it helps engineers assess reliability, schedule maintenance, and minimize downtime, ensuring systems are dependable and cost-effective to operate.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/mtbf-meaning-importance-system-design/)

<sub>Asked at: Google · Topic: system design</sub>
