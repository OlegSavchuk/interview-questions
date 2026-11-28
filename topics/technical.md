# Technical Interview Questions

Technical questions about how software and systems work, from load balancing to debugging, asked in engineering and technical product interviews.

**155 questions.** Each has a short answer here; the full page on Prepin has two sample answers and what the interviewer is checking. Browse them all on [Technical Interview Questions](https://prepin.ai/questions/topic/technical/).

Practice them out loud with a free AI interviewer: [prepin.ai/ai-mock-interview](https://prepin.ai/ai-mock-interview/)

---

### A Data Center Is on Fire: What Do You Do?

First, ensure everyone evacuates safely and alert emergency services. Activate fire suppression if possible, then notify the internal response team. Once the fire is contained, assess the damage, begin disaster recovery, restore data from backups, and communicate progress to stakeholders while following established protocols.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/data-center-fire-response/)

<sub>Asked at: Google · Topic: technical</sub>

### A NUC Fails in a Data Center: How Do You Troubleshoot?

First, identify the failing NUC and check basic hardware aspects like power, connections, and indicators. Review system logs and monitoring tools for errors, then isolate the issue by testing network, storage, and temperature. If unresolved, escalate to hardware replacement or restore from backup images.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/troubleshoot-nuc-failure-data-center/)

<sub>Asked at: Google · Topic: technical</sub>

### A Project With Engineering and How You Set Its Direction

I collaborated with Engineering on a mobile app redesign, using user feedback and analytics to shape priorities. We held regular syncs to align on goals, clarify technical constraints, and iterate on features. My focus was on balancing user needs with technical feasibility, ensuring transparent communication and timely delivery.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/engineering-team-collaboration-project/)

<sub>Asked at: Peloton, Yelp · Topic: technical</sub>

### A Technical Challenge You Overcame (Dropbox)

I once led a migration of our legacy data system to a new cloud platform, facing challenges with data integrity and security. I implemented chunked transfers and automated verification scripts to ensure accuracy. The project finished ahead of schedule and taught me valuable lessons in risk management and technical leadership.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technical-difficulty-successful-navigation/)

<sub>Asked at: Dropbox, Meta (Facebook), Plaid, Slack · Topic: technical</sub>

### A Time You Dealt With a Difficult Technical Stakeholder

I once worked with a technical stakeholder who frequently challenged our approach. I scheduled a one-on-one to understand his concerns, acknowledged his expertise, and explained our rationale. By fostering open communication, we reached a compromise that improved our collaboration and led to a successful project outcome.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technical-stakeholder-challenges/)

### Are you able to code batch normalization using NumPy?

Yes, I can implement batch normalization using NumPy by calculating the mean and variance across the batch, normalizing the inputs, and applying learned scale (gamma) and shift (beta) parameters. This approach ensures stable training and faster convergence in deep neural networks.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/batch-normalization-numpy-interview/)

<sub>Asked at: Apple · Topic: technical</sub>

### Authenticate a NUMERONYMS

To validate a numeronym, check that the string is at least three characters long, the first and last characters are letters, and the middle section consists only of digits. This approach is straightforward and runs in O(n) time, where n is the length of the input string.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/authenticate-numeronyms-stripe/)

<sub>Asked at: Stripe · Topic: technical</sub>

### Best Ways to Join SQL Tables and Why

Using language-specific database drivers, like JDBC for Java or psycopg2 for Python, is optimal for connecting SQL databases due to their efficiency, security via parameterized queries, and direct control. Alternatively, ORMs like Hibernate or SQLAlchemy simplify development and maintenance, but may obscure complex queries.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/optimal-sql-database-connection-methods/)

<sub>Asked at: Google · Topic: technical</sub>

### Build a carousel using plain JavaScript

To build a carousel with vanilla JavaScript, I would structure the HTML with image containers, style them using CSS for positioning and transitions, and use JavaScript to handle image rotation, navigation controls, and responsive resizing. This approach avoids external libraries and demonstrates clear DOM manipulation and event handling skills.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/build-carousel-using-javascript/)

<sub>Asked at: Amazon · Topic: technical</sub>

### Challenges of Deploying ML Models on Serverless

Deploying machine learning models on serverless platforms faces challenges like cold-start latency, resource limitations, and difficult debugging. Solutions include keeping functions warm, using hybrid architectures with containers for heavy workloads, and employing local emulators and observability tools for testing and monitoring.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/developer-challenges-serverless-machine-learning/)

<sub>Asked at: Amazon · Topic: technical</sub>

### Check Balanced Parentheses in Python (Stack Method)

I use the stack method to check for balanced parentheses in Python. I iterate through the string, pushing opening parentheses onto a stack and popping for each closing parenthesis. If the stack is empty at the end and no mismatches occurred, the parentheses are balanced. This approach is efficient and clear.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/balanced-parentheses-python-method/)

<sub>Asked at: Capital One · Topic: technical</sub>

### Count Character Occurrences in a Text File

To count character occurrences in a text file, read the file character by character and use a hash map or dictionary to tally each character's frequency. This approach is efficient, with O(n) time complexity where n is the number of characters. Decide if the count should be case-sensitive or not based on requirements.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/character-count-text-file/)

<sub>Asked at: Andela · Topic: technical</sub>

### Create a key-value database

To create a key-value database, I would use a hashmap or dictionary data structure for O(1) average time complexity on insert, get, and delete operations. For collision handling, I would use separate chaining or open addressing. To scale, I would implement sharding and caching, and consider CAP theorem trade-offs for distributed systems.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/key-value-database-creation/)

<sub>Asked at: Canva, Google · Topic: technical</sub>

### Create a risk management strategy for a data center

A risk management strategy for a data center starts with identifying risks like natural disasters, power loss, cyber threats, and human error. Implement redundancy, strong security protocols, and staff training to mitigate these. Develop disaster recovery and business continuity plans, and regularly review and update the strategy as threats evolve.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/risk-management-data-center-strategy/)

<sub>Asked at: Microsoft · Topic: technical</sub>

### Create a video recommendation system for YouTube

I would design a two-stage recommendation system using candidate generation and ranking, leveraging user behavior data and deep learning models. The system must scale to billions of users and videos, use collaborative filtering, and support continuous improvement via A/B testing. Efficient data storage and processing are critical for performance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/youtube-video-recommendation-system/)

<sub>Asked at: Google · Topic: technical</sub>

### Create the backend architecture for Spotify

I would design Spotify's backend using a microservices architecture with separate services for user management, music streaming, playlists, and search. I would use a mix of SQL and NoSQL databases, implement caching with Redis, and deliver music via a CDN. Load balancers ensure scalability and high availability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/backend-architecture-spotify/)

<sub>Asked at: Microsoft, Spotify · Topic: technical</sub>

### Describe digital advertising to your grandmother

Digital advertising is like the commercials and ads you see on TV or in newspapers, but they appear on the internet instead. You find them on websites, social media, and in emails. Unlike traditional ads, digital ads can be shown to specific people based on their interests. It’s important because most people spend a lot of time online now.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/explaining-digital-advertising-simply/)

<sub>Asked at: Meta (Facebook) · Topic: technical</sub>

### Describe the Critical Rendering Path (CRP)

The Critical Rendering Path is the sequence browsers follow to convert HTML, CSS, and JavaScript into pixels on the screen. It involves building the DOM and CSSOM, creating the render tree, performing layout, and painting. Optimizing CRP by minimizing critical resources and deferring non-essential scripts improves load times and user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/critical-rendering-path-explained/)

### Describe the distinctions between Parquet and Avro

Parquet is a columnar storage format optimized for analytical queries on large datasets, offering efficient compression and query performance. Avro is a row-based format well-suited for write-heavy workloads and streaming data, with strong schema evolution support. Choose Parquet for analytics and Avro for serialization and data interchange.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/parquet-vs-avro-differences/)

### Design a Better UI for a Company Website

I would redesign the website using a clean, responsive layout focused on intuitive navigation and accessibility. By streamlining content, optimizing for mobile, and incorporating modern UI elements like micro-interactions and sticky menus, we can enhance user engagement and satisfaction. Prioritizing fast load times and accessibility ensures a better experience for all users.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/user-interface-improvement-website/)

### Design a Billing System for a Two-Office Medical Practice

Design a secure, cloud-based billing system with a centralized database to support both offices. Ensure HIPAA compliance for patient data, real-time synchronization, and robust user authentication. Use a modular architecture with separate services for billing, patient records, and insurance processing to ensure scalability and reliability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/billing-system-medical-practice-bay-area/)

<sub>Asked at: Google · Topic: technical</sub>

### Design a Call Center Queuing System With N Agents

Implement a centralized queue where incoming requests are assigned to available agents as they become free. Use a thread pool or worker pool pattern with N workers to handle concurrency. This ensures all agents are utilized efficiently and requests are processed in order. Consider load balancing and fairness for optimal performance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/call-center-queuing-system-design/)

### Design a High-Speed Network to the Moon

I would establish a high-speed lunar network using laser communication systems for high bandwidth and low latency, supported by lunar relay satellites for continuous coverage. To ensure reliability, I’d include redundant radio frequency links and weather-resistant ground stations, addressing both performance and resilience in lunar communications.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/high-speed-network-moon-communication/)

<sub>Asked at: Google · Topic: technical</sub>

### Design a Prize for Google's 5 Trillionth Search

I would design a user-focused, privacy-compliant system to identify the 5 trillionth search in real time and reward the user with a unique, lifelong Google account upgrade, integrating premium features across services. The event would be promoted as a global campaign to boost engagement and goodwill.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/design-solution-google-search-prize/)

<sub>Asked at: Google · Topic: technical</sub>

### Design a Radio Station Next-Song Algorithm

Filter the song database using the single user input, such as mood or genre, then select the next song randomly from the filtered set while tracking recently played songs to avoid repeats. Use efficient data structures like hash sets for tracking and ensure the selection process operates in near-constant time for scalability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/algorithm-radio-station-song-selection/)

<sub>Asked at: Google · Topic: technical</sub>

### Design a Unique User ID Allocator With a Reusable Pool

Use a set or queue to manage available User IDs, allowing O(1) allocation and release. When allocating, remove and return an ID; when releasing, add the ID back. This ensures uniqueness and efficient reuse of IDs. For persistence and concurrency, a database-backed approach may be required.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/unique-user-id-retrieval-module/)

<sub>Asked at: Dropbox · Topic: technical</sub>

### Design a URL Shortener Like Bit.ly

To design a URL shortener like Bit.ly, I would use a REST API with endpoints to create and resolve short URLs, storing mappings in a key-value database. Unique short codes can be generated using a base62-encoded counter or hash. I'd ensure scalability with sharding and address security by validating URLs and preventing abuse.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/url-shortening-service-design/)

<sub>Asked at: Microsoft · Topic: technical</sub>

### Design a Web App for Selling Tickets

I would design a scalable, fault-tolerant web application using a three-tier architecture: client interface, application server, and database. To prevent double booking, implement transactional locking or distributed queues. Use load balancers and horizontal scaling to handle high traffic, and ensure security with HTTPS and secure payment gateways.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/web-application-ticket-sales-design/)

<sub>Asked at: Amazon, Google · Topic: technical</sub>

### Design a Web Page Content Classification Engine

I would build a content classification engine using web scraping for data collection, NLP preprocessing, and train a machine learning model such as a transformer or SVM. The system would be evaluated for accuracy and deployed via a scalable API. Key trade-offs include model complexity versus inference speed.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/webpage-content-classification-engine/)

<sub>Asked at: DoubleVerify · Topic: technical</sub>

### Design an A/B Testing and Experimentation Platform

I would build an A/B testing platform using feature flags to randomly assign users to control and variant groups. The system would track user interactions, collect relevant metrics, and analyze statistical significance. Tools like Google Analytics or a custom backend can be used for data collection and experiment management.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/experiment-system-ab-testing/)

<sub>Asked at: Google · Topic: technical</sub>

### Design an Autocomplete Search Results Page

I would use a Trie data structure to efficiently store and retrieve prefix matches for autocomplete, achieving O(L) search time. To handle typos, I would implement fuzzy matching using edit distance algorithms. For scalability, I would partition data and cache frequent queries. The UI would provide real-time, ranked suggestions.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/autocomplete-search-results-approach/)

<sub>Asked at: Google · Topic: technical</sub>

### Design Front-End and Back-End Systems for a Food Truck

I would build a mobile-friendly front-end with React for browsing the menu, placing orders, and secure payments. The back-end would use Node.js and a relational database to manage orders, inventory, and user data, with REST APIs connecting the systems for real-time updates and smooth integration.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/food-truck-system-development/)

<sub>Asked at: Microsoft · Topic: technical</sub>

### Design Google Docs for Collaborative Photo Editing

I would design a cloud-based photo editor supporting real-time multi-user collaboration, live cursors, and commenting. Efficient image diffing and robust version control would enable seamless edits. Security would be ensured with user authentication and access controls, while scalable cloud resources would maintain performance as usage grows.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/collaborative-photo-editing-tool/)

<sub>Asked at: Google · Topic: technical</sub>

### Design Google Maps to Load in Under 100 ms

To load Google Maps in under 100 ms, use a global CDN for map tiles and vector data, aggressive client and server caching, and efficient data partitioning like quad-trees. Employ load balancing and edge computing to reduce latency, and optimize front-end rendering for fast, incremental map display.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/google-maps-architecture-performance/)

<sub>Asked at: Google · Topic: technical</sub>

### Design Infrastructure to Query and Sort Planet Data

I would choose a relational database like SQL for structured planet data, creating a schema with key attributes such as name, mass, and orbit. SQL’s built-in querying and sorting features enable efficient data retrieval. For scalability, I would use partitioning or sharding to manage large datasets effectively.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/data-querying-sorting-planets/)

<sub>Asked at: Myriad · Topic: technical</sub>

### Detect and Block Fraud on Dropbox's Free Tier

Implement a layered system using behavioral analytics, machine learning for anomaly detection, and rule-based filters to identify fraudulent users on Dropbox's free tier. Ensure user privacy, minimize false positives with an appeals process, and regularly update models based on feedback to improve accuracy.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/fraud-prevention-freemium-users/)

<sub>Asked at: Microsoft · Topic: technical</sub>

### Detect Bald Eagle Photos Taken in National Parks

I would use a convolutional neural network to detect bald eagles in images and check for GPS metadata to verify if the photo was taken in a national park. If GPS data is missing, I would train a separate model to recognize national park environments. I would evaluate performance using precision, recall, and F1 score.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/image-recognition-bald-eagle-national-park/)

<sub>Asked at: Google · Topic: technical</sub>

### Explain Cloud Computing to Your Grandmother

Cloud computing is like keeping your important things in a safe deposit box at the bank instead of at home. You can get them whenever you need, from anywhere, as long as you have permission. This way, you don’t have to worry about losing them if something happens at home.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/cloud-computing-explained-simply/)

<sub>Asked at: Google, Google Cloud (GCP) · Topic: technical</sub>

### Explain Deep Learning to a Non-Technical Audience

Deep learning is a type of artificial intelligence where computers learn to recognize patterns and make decisions by analyzing large amounts of data, much like how people learn from experience. For example, it powers features like voice assistants, facial recognition in photos, and movie recommendations on streaming platforms.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/deep-learning-explained-non-technical/)

<sub>Asked at: Google, LendingClub · Topic: technical</sub>

### Explain the Architecture of the Platform You Work On

Our platform is built on a microservices architecture using Spring Boot for service development, with PostgreSQL and MongoDB for data storage. Services communicate via REST APIs and RabbitMQ for asynchronous events. We use Docker and Kubernetes for containerization and orchestration, and OAuth2 for security. CI/CD is managed through Jenkins pipelines.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/platform-architecture-explanation-mastercard/)

<sub>Asked at: Mastercard · Topic: technical</sub>

### Explain the idea of scalability

Scalability is a system's ability to handle increased load by adding resources efficiently. It can be achieved through vertical scaling, by upgrading hardware, or horizontal scaling, by adding more machines. A scalable system maintains performance as demand grows, which is critical for services like Amazon that must support millions of users.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/scalability-concept-explained/)

<sub>Asked at: Amazon · Topic: technical</sub>

### Familiarity with machine learning

I have hands-on experience with supervised and unsupervised machine learning, mainly using Python, Scikit-Learn, and TensorFlow. My projects include building classification models, clustering algorithms, and neural networks for real-world datasets. I am comfortable with data preprocessing, model evaluation, and hyperparameter tuning. Notably, my work improved prediction accuracy and business outcomes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/familiarity-with-machine-learning/)

<sub>Asked at: Anomaly · Topic: technical</sub>

### File Storage vs Object Storage vs Blob Storage

File storage uses a hierarchical structure of files and folders, ideal for shared access in small networks. Object storage organizes data as objects with metadata and unique IDs, enabling high scalability for unstructured data. Blob storage is optimized for storing large, unstructured binary data like images or videos, often used in web applications.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/file-storage-vs-object-storage/)

<sub>Asked at: Amazon · Topic: technical</sub>

### Find Common Free Time Slots Across Calendars

To find common free time slots across calendars, first merge all busy intervals from each person's schedule, then identify the gaps between these merged intervals. This approach efficiently finds overlapping free times and handles edge cases, such as no overlap. The overall complexity is O(N log N) due to sorting intervals.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/algorithm-identify-free-times/)

<sub>Asked at: Google · Topic: technical</sub>

### Find the Kth Smallest Element in an Unsorted Array

To find the Kth smallest element in an unsorted array, first sort the array using any efficient sorting algorithm, such as quick sort or merge sort, which typically operate in O(n log n) time. Then, return the element at index k-1, since array indexing starts at zero. Handle invalid k values appropriately.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sorted-array-element-position/)

<sub>Asked at: Philips · Topic: technical</sub>

### Find the Line Through the Most Points on a 2D Plane

Use a hash map to group points by the slope and intercept of the line passing through each pair, tracking the count for each unique line. The line with the highest count intersects the most points. Handle vertical lines and duplicate points as special cases. This approach has O(n^2) time complexity.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/algorithm-intersecting-points-2d-plane/)

<sub>Asked at: Google · Topic: technical</sub>

### Google LeetCode Medium: Permutations With Dynamic Programming

To generate all permutations using dynamic programming, iteratively build permutations by inserting each new element into every possible position of existing permutations. This approach has O(N!) time and space complexity, as there are N! permutations for N elements. Clarify assumptions and explain your algorithm's steps and complexity.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/leetcode-medium-dynamic-programming-permutations/)

<sub>Asked at: Google · Topic: technical</sub>

### Handle Negative YouTube Feedback With Engineering

I would first clarify the user's feedback to fully understand the issue, then document all relevant details before communicating it clearly to the engineering team. I would follow up on the resolution process and keep the user updated, ensuring their concerns are addressed and communication remains transparent.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/manage-negative-feedback-youtube/)

<sub>Asked at: Google, Youtube · Topic: technical</sub>

### How Do Image and Text Compression Work?

Image compression reduces file size by removing redundant or less important visual information, using lossy or lossless methods. Text compression minimizes file size by identifying and encoding repeated patterns or frequent characters. Both aim to reduce data size, but image compression leverages perceptual irrelevance, while text compression relies on data redundancy.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/image-text-compression-process/)

<sub>Asked at: Google · Topic: technical</sub>

### How do self-driving cars operate?

Self-driving cars use sensors such as LiDAR, radar, and cameras to detect their surroundings. AI and machine learning analyze this data to make driving decisions like steering and braking. These systems allow the vehicle to navigate roads safely, but challenges remain with unpredictable events and complex environments.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/self-driving-cars-operation/)

<sub>Asked at: Cruise · Topic: technical</sub>

### How Do You Choose the Right ML Algorithm?

I first determine the problem type, like classification or regression, and assess the dataset’s size and quality. I consider resource constraints and relevant performance metrics. Then I test several algorithms using cross-validation to identify which one best fits the system’s needs and goals.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ml-algorithm-selection-steps/)

<sub>Asked at: Google · Topic: technical</sub>

### How Do You Learn a New Technology for a New Program?

To learn a new technology, I start with thorough research and foundational tutorials to understand core concepts. I then apply this knowledge by building small projects or prototypes. I seek feedback from experienced peers and stay open to learning from mistakes. This approach ensures both theoretical understanding and practical proficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/learning-new-technology-steps/)

<sub>Asked at: Google · Topic: technical</sub>

### How Do You Prioritize Performance Work Against Features?

I balance enhancing performance and adding features by evaluating user impact, business goals, and technical feasibility. I use frameworks like RICE or MoSCoW to prioritize based on data, ensuring the most critical needs are addressed first while aligning with strategic objectives and resource availability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/project-manager-performance-prioritization/)

<sub>Asked at: Asana · Topic: technical</sub>

### How Do YouTube Video Recommendations Work?

YouTube's video recommendation system uses user profiling, content analysis, and collaborative filtering. It examines your watch history, interactions, and preferences, analyzes video metadata and content, and finds patterns among similar users to suggest videos tailored to your interests and maximize engagement.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/youtube-video-recommendation-feature/)

<sub>Asked at: Google · Topic: technical</sub>

### How Does an Email Travel From Outlook to Gmail?

When sending an email from Outlook to Gmail, the Outlook client submits the email to its SMTP server, which routes the message to Gmail's mail servers based on the recipient's address. Gmail's server receives and stores the email, making it available for the recipient to access in their Gmail inbox.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/outlook-to-gmail-email-process/)

<sub>Asked at: Microsoft · Topic: technical</sub>

### How Does Communication Between Mars and Earth Work?

Communication between Mars and Earth relies on radio waves, transmitted via NASA's Deep Space Network and often relayed by Mars orbiters. Due to the vast distance, signals take 3 to 22 minutes one-way, so Mars rovers use onboard autonomy to handle tasks during communication delays.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/mars-earth-communication-process/)

<sub>Asked at: Google · Topic: technical</sub>

### How Does Google Maps Calculate ETA?

Google Maps calculates ETA by first finding the optimal route with algorithms like Dijkstra's or A star. It then adjusts the estimate using real-time traffic data, historical travel times, and live user location data. Machine learning models help predict future traffic, making the ETA accurate and dynamic.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/google-maps-estimated-time-arrival/)

<sub>Asked at: Google, Funding Societies · Topic: technical</sub>

### How Should Engineering Choose Third-Party Products?

I recommend starting by gathering detailed requirements and budget constraints, then researching and shortlisting products based on compatibility, reliability, support, and vendor reputation. Arrange demos and trials, involve the team in testing, and collect feedback. Present a comparative analysis to ensure the chosen product aligns with long-term project goals and maintainability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/engineering-team-third-party-product-recommendations/)

<sub>Asked at: Motorola · Topic: technical</sub>

### How to Calculate Sample Size for an A/B Test

To determine the required sample size for an A/B test, define your minimum detectable effect, significance level (alpha), and desired statistical power (typically 80%). Use these values in a standard sample size formula or calculator, factoring in baseline conversion rates, to ensure your test can detect meaningful differences.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ab-test-sample-size-calculation/)

### How to Run an A/B Test on a New Feature

To conduct an A/B test on a new feature, define your objective and success metrics, then randomly split users into control and test groups. Launch the feature to the test group, collect data, and analyze results for statistical significance. Use findings to decide on a full rollout or further iteration.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ab-testing-new-feature-process/)

### How Would MS Paint Features Work Inside Google Docs?

Integrate a Drawing Mode in Google Docs using HTML5 Canvas or SVG for MS Paint-like tools. Users could draw, edit, and insert images directly into documents. Real-time collaboration would leverage Google Docs' sync features. Main challenges include seamless UI integration, performance, and maintaining document compatibility.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/google-docs-paint-functionality/)

<sub>Asked at: Google · Topic: technical</sub>

### How Would You Choose a Programming Language for a Product?

I would evaluate the product’s technical requirements, such as performance, scalability, and security, as well as the team’s expertise and familiarity with different languages. I’d also consider Google’s existing technology stack and infrastructure to ensure compatibility and maintainability. Balancing these factors helps select the most effective programming language for the project.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/selecting-programming-language-google/)

<sub>Asked at: Google · Topic: technical</sub>

### How would you create a database for Google Translate?

I would use a NoSQL document-oriented database to store translation pairs, metadata, and user feedback for scalability and flexibility. Each entry would include source text, translations, usage data, and user corrections. Sharding and indexing would ensure high performance, and regular archiving would manage data growth.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/database-design-google-translate/)

<sub>Asked at: Google · Topic: technical</sub>

### How Would You Debug an Instagram Connection Problem?

I would start by checking if the device has a stable internet connection and whether other apps are working. If the issue is isolated to Instagram, I would update the app, clear its cache, and check for device or OS updates. If the problem persists, I would verify if Instagram is experiencing server outages.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/identify-instagram-connection-issues/)

<sub>Asked at: Meta (Facebook) · Topic: technical</sub>

### How would you describe Twitter to an older individual?

Twitter is like a digital bulletin board where people post short messages, called tweets, to share news, opinions, or updates. You can follow others to see their posts in your feed, and interact by replying or sharing. It helps people stay connected and informed about topics or people they care about.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/twitter-explanation-for-seniors/)

<sub>Asked at: Google · Topic: technical</sub>

### How Would You Design a News Feed Algorithm for Google?

I would design a newsfeed algorithm using machine learning models that focus on user personalization, content relevance, and source credibility. The system would leverage user data, combine collaborative and content-based filtering, and incorporate quality checks to filter misinformation. Effectiveness would be measured by engagement metrics like click-through rate and session duration.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/newsfeed-algorithm-approach-google/)

<sub>Asked at: Google, Waymo · Topic: technical</sub>

### How Would You Detect Bias in Your Data?

To detect bias in your data, analyze the data collection process for over- or under-representation of groups and use statistical tests to compare distributions across key variables. Visualizations like histograms or boxplots can also reveal skewed data, helping to identify potential sources of bias.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/identify-bias-in-data/)

### How Would You Evaluate a Major Ranking Algorithm Change?

I would assess the modification by defining clear success metrics, running extensive offline and online tests, and analyzing impact on key user and business outcomes. I would also ensure robust risk management with a rollback plan and monitor post-launch results to make adjustments if needed.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ranking-algorithm-modification-criteria/)

<sub>Asked at: Google · Topic: technical</sub>

### How Would You Improve Amazon Seller Central Listings?

To enhance Amazon Seller Central listings, I would optimize titles and descriptions with relevant keywords, use high-quality images and videos, and ensure competitive pricing. I’d also encourage customer reviews, respond to feedback, and monitor analytics to continually improve conversion rates and visibility.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/amazon-seller-central-listing-enhancement/)

### How Would You Improve CDN Performance?

To enhance CDN performance, I would optimize caching strategies at edge servers, implement efficient load balancing, and select server locations based on user distribution. Additionally, I would leverage analytics to identify bottlenecks and adjust configurations. These steps help reduce latency, improve reliability, and ensure faster content delivery.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/cdn-performance-enhancement-strategies/)

<sub>Asked at: Asana · Topic: technical</sub>

### How Would You Launch Reactions on Facebook?

I would start by identifying user needs for more expressive reactions, then design intuitive UI options. Next, I’d collaborate with engineering to implement and test the feature, run a limited beta for feedback, iterate based on results, and finally launch globally while monitoring engagement metrics.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/introducing-reactions-facebook/)

<sub>Asked at: Meta (Facebook) · Topic: technical</sub>

### How Would You Measure Performance of CatGifs.com?

I would measure CatGifs.com’s performance by tracking metrics like page load time, server response time, and error rates, as well as user engagement indicators such as bounce rate and session duration. Tools like Google PageSpeed Insights and real user monitoring can help identify and address performance bottlenecks.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/assessing-website-performance-methods/)

<sub>Asked at: Asana · Topic: technical</sub>

### How Would You Rebuild WordPerfect With Today's Technology?

I would rebuild WordPerfect as a cloud-based, cross-platform word processor with real-time collaboration, AI-powered writing assistance, and seamless integration with popular cloud storage and productivity tools. This approach leverages current technology trends and user needs, positioning WordPerfect to regain relevance and expand its market share.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/redesign-wordperfect-market-share/)

<sub>Asked at: Google · Topic: technical</sub>

### If I am knowledgeable in coding

Yes, I am knowledgeable in coding and have applied my skills in Python and JavaScript to automate workflows and improve user interfaces. My coding expertise has helped streamline processes, save time, and enhance product quality. I enjoy leveraging programming to solve problems and drive team efficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/coding-knowledge-interview-freightos/)

<sub>Asked at: Freightos · Topic: technical</sub>

### Improve Real-Time Collaboration in Google Docs

I would add a live activity sidebar that shows who is editing which part of the document in real time, making collaboration more transparent. Additionally, I would improve the version history by allowing users to filter changes by collaborator and time, which would make tracking edits and resolving conflicts easier.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/enhancing-google-docs-collaboration/)

<sub>Asked at: Google · Topic: technical</sub>

### Improve Smartphones for Users With Poor Data Coverage

Enhance smartphones for users with poor data coverage by optimizing apps for offline use and implementing data-saving modes. Enable automatic switching between networks and provide clear data usage alerts. These steps ensure essential functions remain accessible and help users manage limited connectivity more effectively.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/enhancing-smartphone-experience-limited-data/)

<sub>Asked at: Google · Topic: technical</sub>

### Key Metrics for Uber's Success in a New City (Ops View)

Key metrics for assessing Uber's success in a new city from an administrative perspective include user growth rate, driver retention, revenue growth, and operational efficiency. Monitoring these indicators helps ensure sustainable expansion, effective resource allocation, and a positive experience for both riders and drivers.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/uber-success-metrics-new-city/)

<sub>Asked at: Swiggy · Topic: technical</sub>

### Linux Debugging Interview Questions

For Linux debugging, I use tools like gdb for application crashes, strace for tracing system calls, and journalctl or syslog for analyzing logs. I systematically isolate issues by reproducing errors, examining logs, and using monitoring tools like top or htop to check system resources. This approach helps identify root causes efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/linux-debugging-interview-questions/)

<sub>Asked at: Google · Topic: technical</sub>

### Make a Fair Coin From a Biased Coin Function

To make a fair coin from a biased coin, use the Von Neumann method: flip the biased coin twice and return the result only if the outcomes differ. If the first flip is heads and the second is tails, return heads; if tails then heads, return tails. This ensures equal probability for both outcomes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/biased-coin-equal-likelihood-function/)

<sub>Asked at: LinkedIn · Topic: technical</sub>

### Manage Inventory of Active Monitor Models (ServiceNow)

I would use a FIFO inventory approach, ensuring older monitor models are distributed first to minimize waste and keep inventory fresh. Inventory management software can help track model quantities and automate alerts for low stock, supporting a smooth transition as new monitor models are introduced alongside existing ones.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/monitor-inventory-management-techniques/)

<sub>Asked at: Service Now · Topic: technical</sub>

### Multiply Two Numbers Represented as Arrays

The best approach is to convert each array into its integer value, multiply the integers, and then convert the product back into an array of digits. Care must be taken to handle leading zeros in the output. This method demonstrates array manipulation and understanding of number representation.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/array-product-of-integers/)

<sub>Asked at: Google · Topic: technical</sub>

### Office 365 vs Exchange Online: What's the Difference?

Office 365 is a comprehensive suite of Microsoft productivity tools, including Word, Excel, Teams, and more, delivered via the cloud. Exchange Online is a cloud-based email and calendaring service, available as part of Office 365 or standalone. Office 365 covers a broader range of services, while Exchange Online focuses specifically on email.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/office-365-vs-exchange-online/)

<sub>Asked at: Google · Topic: technical</sub>

### Pick an Instacart Metric and Explain How You'd Get the Data

I would focus on the metric of basket size, which measures the average number of items per order. To gather this data, I’d analyze order records from Instacart’s database, aggregating item counts per order and calculating the average over a set period. This helps identify purchasing trends and opportunities for upselling.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/instacart-metric-data-gathering/)

<sub>Asked at: Instacart · Topic: technical</sub>

### Points nearest to the origin

To find the point nearest to the origin, calculate the Euclidean distance for each point and track the minimum. For N points in D dimensions, this brute-force approach runs in O(ND) time. For large datasets or to find the K closest points, use a heap for greater efficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/points-nearest-to-origin/)

<sub>Asked at: Amazon · Topic: technical</sub>

### Pull USDA Data Into Google Nutrition: Design the Algorithm

I would design an algorithm that fetches nutrition data from the USDA API, parses and transforms it to match Google Nutrition's schema, and ensures accurate mapping of fields. The process would include error handling, data normalization, and efficient caching for performance. Python or Node.js would be suitable for implementation.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/usda-data-retrieval-algorithm/)

<sub>Asked at: Google · Topic: technical</sub>

### Reduce Bandwidth Usage in a Video Streaming App

To decrease bandwidth usage in a video streaming app, I would implement adaptive bitrate streaming and efficient video compression. I would also leverage content delivery networks to serve content closer to users. Key metrics to monitor include average bitrate, buffering ratio, startup time, and CDN cache-hit ratio to ensure optimal performance and user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/decrease-bandwidth-video-streaming/)

<sub>Asked at: Google · Topic: technical</sub>

### Release and Branching Approach

A strong release and branching approach, like Git Flow or GitHub Flow, ensures code stability and enables parallel development. It separates production-ready code from ongoing work, streamlining releases and minimizing conflicts. I have implemented these strategies to improve deployment reliability and team efficiency while reducing integration issues.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/release-branching-approach/)

<sub>Asked at: Google, Toptal · Topic: technical</sub>

### Ripple Technical Interview With the Director: What Was Asked

I would clarify my understanding of the job role, express openness to learning new skills, and emphasize my adaptability. If asked to address tasks outside my defined responsibilities, I would communicate transparently and work collaboratively while ensuring that best practices and standards are maintained.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/director-interview-questions-coding-practices/)

<sub>Asked at: Ripple · Topic: technical</sub>

### Run an ML Model on the Server or on the Client?

For an application serving millions of users, I would deploy the ML model on the server side. This ensures consistent performance across devices, simplifies updates and maintenance, and protects the model from reverse engineering. Client-side deployment is only preferable if offline or real-time predictions are crucial and the model is lightweight.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ml-model-server-client-implementation/)

<sub>Asked at: Google · Topic: technical</sub>

### Should Asana Prioritize Enterprise Over Consumer Performance?

Asana should prioritize optimizing performance for enterprise users, since they have complex needs and are key to revenue. However, it is important not to neglect consumers, as they drive adoption and brand growth. A balanced approach ensures both user segments are satisfied and supports long-term business success.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/asana-enterprise-performance-optimization/)

<sub>Asked at: Asana · Topic: technical</sub>

### SQL: Find the Least Efficient Delivery Driver

To find the least efficient delivery driver, aggregate total deliveries and total driving hours per driver over the past two months, then compute efficiency as deliveries divided by hours. Sort drivers by efficiency in ascending order and select the one with the lowest value. This approach ensures you identify the driver with the lowest deliveries per hour.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sql-query-driver-efficiency-deliveries/)

<sub>Asked at: Instacart · Topic: technical</sub>

### Stateless vs Stateful Firewalls: What's the Difference?

Stateless firewalls filter packets based solely on predefined rules without tracking connection states, making them fast but less secure. Stateful firewalls monitor the state of active connections, allowing for more context-aware filtering and better security, though they require more resources and processing power.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/stateless-vs-stateful-firewalls/)

<sub>Asked at: Amazon · Topic: technical</sub>

### Sticky Sessions vs Storing Sessions in the Database

I prefer storing sessions in the database for greater reliability and scalability, as it allows any server to access user session data, enabling true load balancing and resilience to server failures. Sticky sessions can simplify implementation but can cause uneven load and risk data loss if a server goes down.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/web-application-user-session-management/)

<sub>Asked at: Amazon · Topic: technical</sub>

### System Design: A Peer-to-Peer Mobile Chess App

I would use a peer-to-peer architecture with WebRTC for real-time communication between devices, Flutter for the mobile front end, and local storage like SQLite for game state persistence. Game logic would run on each device, ensuring moves are validated and synchronized. The system must handle reconnection and game recovery gracefully.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/mobile-app-peer-to-peer-chess/)

<sub>Asked at: Google · Topic: technical</sub>

### System Design: Electoral System

Design a scalable, fault-tolerant voting system using a distributed database like Cassandra for national elections, ensuring vote uniqueness and security through identity verification and marking users as voted. Use microservices for scalability and separation of concerns, and implement real-time result updates with a reactive frontend.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/electoral-system-design-interview/)

<sub>Asked at: Meta (Facebook) · Topic: technical</sub>

### Tell a fifth grader what an SDK is

An SDK, or Software Development Kit, is like a special toolbox for programmers. It gives them everything they need—like tools, instructions, and parts—to build apps or software more easily. Just like a LEGO set helps you build cool things, an SDK helps create computer programs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sdk-explained-for-kids/)

<sub>Asked at: Unilever · Topic: technical</sub>

### Tell Me About a Disagreement With Engineering (Airbnb)

I once disagreed with Engineering over adopting a new technology for a time-sensitive project. I explained the risks of a steep learning curve and proposed using our existing stack. After a collaborative discussion, we agreed on the proven technology and delivered on time. This reinforced the value of open, respectful dialogue.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/engineering-team-disagreement-example/)

<sub>Asked at: Airbnb, MasterClass, Yelp · Topic: technical</sub>

### Tell Me About a Project With Technical Tradeoffs

In a recent project, I had to choose between building a custom authentication system or integrating a third-party service. Due to time constraints and the need for rapid deployment, I opted for the third-party solution, which accelerated delivery but limited customization. This compromise allowed us to meet deadlines and scale quickly.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technical-compromises-project-asana/)

<sub>Asked at: Asana · Topic: technical</sub>

### The most direct route in a graph

The most direct route in a graph is the shortest path between two nodes, minimizing total edge weight. Dijkstra's algorithm efficiently finds this path in graphs with non-negative weights using a priority queue, while Bellman-Ford handles graphs with negative weights. The choice depends on edge weight constraints and graph structure.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/direct-route-graph-interview/)

<sub>Asked at: Amazon · Topic: technical</sub>

### Three Technology Trends That Will Shape the Next Decade

The three leading technology trends set to transform industries over the next decade are artificial intelligence and machine learning, blockchain technology, and the Internet of Things. AI will automate processes and enhance decision-making, blockchain will enable secure, decentralized transactions, and IoT will connect devices for smarter operations across sectors.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technology-trends-transform-industries/)

<sub>Asked at: Amazon, Google · Topic: technical</sub>

### Time and Space Complexity of Sorting Algorithms

Sorting algorithms differ in time and space complexities. MergeSort has O(n log n) time and O(n) space, QuickSort averages O(n log n) time and O(log n) space, while Bubble, Insertion, and Selection Sorts have O(n^2) time and O(1) space. Choice depends on input size and memory constraints.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sorting-algorithms-time-space-complexity/)

<sub>Asked at: Capital One · Topic: technical</sub>

### Train and Deploy a License Plate Detection Model

I would collect and label a diverse dataset of license plate images, train a convolutional neural network, and optimize it for real-time inference. For deployment, I'd evaluate latency, privacy, and scalability needs to choose between on-premise and cloud. On-premise offers low latency and privacy, while cloud provides scalability and easier management.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/machine-learning-license-plate-detection/)

<sub>Asked at: Google · Topic: technical</sub>

### Troubleshoot a Slow Build or CI System

To troubleshoot a slow build or CI system, first analyze logs and recent changes to identify bottlenecks, such as inefficient code, dependency issues, or hardware limitations. Use monitoring tools to pinpoint resource constraints and optimize build steps by enabling caching and parallelization. Prioritize fixing the most impactful issues for faster builds.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/troubleshoot-ci-build-processes/)

<sub>Asked at: Google · Topic: technical</sub>

### Two questions about SQL and one question about Python

For SQL questions, I would demonstrate proficiency with SELECT queries, joins, and data manipulation commands. For Python, I would show my ability to write clear, efficient code for data analysis tasks, using built-in functions or libraries like Pandas. I am comfortable integrating both technologies for data-driven solutions.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sql-python-interview-questions/)

<sub>Asked at: Yelp · Topic: technical</sub>

### Users Get Logged Out Behind a Load Balancer: Why?

Users are likely being logged out because the load balancer is not configured for session persistence. Without sticky sessions or shared session storage, requests may go to different servers that do not recognize the user's session. To fix this, enable sticky sessions or use centralized session storage.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/load-balancer-session-timeout-issues/)

<sub>Asked at: Amazon · Topic: technical</sub>

### verify palindrome with certain variations

To verify a palindrome with variations, preprocess the string by converting to lowercase and removing non-alphanumeric characters. Then compare the cleaned string to its reverse. This approach is efficient, with O(n) time complexity, and handles edge cases like spaces, punctuation, and mixed case.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/verify-palindrome-variations/)

<sub>Asked at: Deutsche Bank · Topic: technical</sub>

### Walk Me Through Your Product's Technical Architecture

Our product uses a microservices architecture with each service developed in Java and Spring Boot, communicating via REST APIs. We use MySQL and MongoDB for data storage, RabbitMQ for asynchronous messaging, and Docker with Kubernetes for container orchestration and scaling. This setup allows independent deployment and robust scalability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technical-product-structure-explanation/)

<sub>Asked at: Amazon, Dell, Meta (Facebook) · Topic: technical</sub>

### What Affects LinkedIn's Performance Across Markets?

LinkedIn's performance varies by market due to factors like user behavior, local competition, regulatory challenges, and cultural alignment. Success depends on adapting features to local needs, supporting multiple languages, and ensuring strong digital infrastructure. Real-world examples, such as regulatory hurdles in China, illustrate these impacts.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/linkedin-performance-market-factors/)

<sub>Asked at: LinkedIn · Topic: technical</sub>

### What are the differences between OLTP and OLAP?

OLTP (Online Transaction Processing) systems handle high volumes of simple, real-time transactions like inserts, updates, and deletes, ensuring data integrity for day-to-day operations. OLAP (Online Analytical Processing) systems focus on complex queries and data analysis, enabling multi-dimensional views for business intelligence and reporting.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/oltp-vs-olap-differences/)

<sub>Asked at: Amazon · Topic: technical</sub>

### What Are the Downsides of Collecting Too Much User Data?

Collecting too much user data can complicate data management, increase storage costs, and make analysis harder. It also heightens privacy risks and can erode user trust. Ethically, it's important to gather only necessary information to protect users and comply with data protection standards.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/consequences-excessive-user-data/)

### What aspect of technology excites you the most?

Artificial intelligence excites me the most because of its transformative potential across industries. I am inspired by how AI can solve complex problems, automate mundane tasks, and create new opportunities for innovation. This passion drives me to stay updated on advancements and integrate AI solutions into my work.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technology-aspect-excites-you/)

<sub>Asked at: Microsoft · Topic: technical</sub>

### What Can Go Wrong When Consuming Third-Party Data?

Consuming third-party data can lead to issues such as poor data quality, security vulnerabilities, and compliance risks with privacy laws. It's important to validate the data, assess the provider's reliability, and ensure legal agreements are in place to protect your organization.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/third-party-data-issues/)

<sub>Asked at: Shopify · Topic: technical</sub>

### What distinguishes authentication from authorization?

Authentication verifies the identity of a user or system, ensuring they are who they claim to be. Authorization determines what actions or resources that authenticated user is permitted to access. Authentication always precedes authorization, and both are critical for secure systems. For example, logging in is authentication; accessing files is authorization.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/authentication-vs-authorization/)

<sub>Asked at: Amazon · Topic: technical</sub>

### What distinguishes TCP from UDP?

TCP is a connection-oriented protocol that ensures reliable, ordered delivery of data, making it suitable for applications requiring accuracy. UDP is connectionless, faster, and does not guarantee delivery or order, making it better for real-time applications where speed is prioritized over reliability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/tcp-vs-udp-differences/)

<sub>Asked at: Meta (Facebook) · Topic: technical</sub>

### What does a web server request entail?

A web server request consists of a request line with the HTTP method, URL, and protocol version, followed by headers that provide additional information, and sometimes a body containing data. These components enable the server to understand and process the client's request accurately.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/web-server-request-explained/)

<sub>Asked at: LinkedIn · Topic: technical</sub>

### What does CIDR stand for?

CIDR stands for Classless Inter-Domain Routing. It replaced the older Classful IP addressing system to allow for more flexible and efficient allocation of IP addresses. By using variable-length subnet masking, CIDR helps reduce IP address waste and improves routing efficiency, especially in large networks.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/cidr-definition-technical-interview/)

<sub>Asked at: Amazon · Topic: technical</sub>

### What does DNS stand for?

DNS stands for Domain Name System. It is a core internet technology that translates user-friendly domain names into numerical IP addresses, allowing computers to locate and communicate with each other. DNS makes it possible for users to access websites using memorable names instead of numeric addresses.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/dns-definition-technical-interview/)

<sub>Asked at: Amazon · Topic: technical</sub>

### What does idempotent mean in the context of APIs?

Idempotent in APIs means that repeating the same request multiple times results in the same effect as making it once, with no further changes to the server state. This ensures reliability in cases like network retries. HTTP methods such as GET, PUT, and DELETE are typically idempotent.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/idempotent-apis-meaning/)

### What does Identity and Access Management (IAM) mean?

Identity and Access Management (IAM) is a framework of policies and technologies that ensures only authorized users have access to specific resources. It manages user identities, authentication, and permissions, helping organizations control access, improve security, and streamline user management. IAM reduces risk and enhances compliance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/identity-access-management-iam/)

### What does RAC stand for in Oracle?

RAC stands for Real Application Clusters in Oracle. It allows multiple servers to run a single Oracle database, providing high availability and scalability. RAC ensures that if one server fails, others can continue processing, and it distributes workloads across nodes for better performance. This is essential for mission-critical applications.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/rac-definition-oracle/)

<sub>Asked at: Amazon · Topic: technical</sub>

### What Happens When the JVM Collects a Static Field?

The JVM Garbage Collector does not free static properties of a class because static fields are associated with the class itself, not with any instance. As long as the class is loaded, its static properties remain in memory for the application's lifetime and are not eligible for garbage collection.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/jvm-garbage-collector-static-property/)

### What Happens When You Request an Uber Ride?

When you request a ride on Uber, the app sends your pickup and destination to their servers, which estimate fare and match you with a nearby driver. You can prepare by saving frequent locations and enabling location services for faster requests. Pre-loading payment info and preferences also streamlines the process.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/uber-ride-request-process/)

<sub>Asked at: Uber · Topic: technical</sub>

### What If Your User Survey Gets Too Few Responses?

If my user survey gets too few responses, I would follow up with non-responders, consider offering incentives, and review the survey for clarity and length. If needed, I would expand the target audience to reach more participants. These steps help ensure I collect enough data for meaningful analysis.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/user-survey-respondent-recruitment-steps/)

### What Improves a Website's Response Time and Latency?

Key elements to improve website response time and latency include using a content delivery network, enabling caching, optimizing server and database performance, minimizing HTTP requests, and compressing files. Each of these steps reduces delays and ensures faster content delivery to users, resulting in a better user experience.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/website-response-time-latency/)

<sub>Asked at: Google · Topic: technical</sub>

### What Is a DoS Attack and How Do You Mitigate It?

A DoS attack is a cyberattack where an attacker floods a system or network with excessive traffic, making it unavailable to legitimate users. To mitigate DoS attacks, use firewalls, intrusion detection systems, rate limiting, and load balancers, and consider cloud-based DoS protection services for large-scale threats.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/dos-attack-mitigation-strategies/)

<sub>Asked at: Google · Topic: technical</sub>

### What is an API, and how does it function?

An API, or Application Programming Interface, is a set of rules that allows different software systems to communicate with each other. It defines how requests and responses should be structured, enabling secure and efficient data exchange. For example, a weather app uses an API to fetch weather data from a remote server.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/what-is-an-api-function/)

<sub>Asked at: Apple, Spotify, Stripe · Topic: technical</sub>

### What is caching, and what purpose does it serve?

Caching is the process of storing copies of frequently accessed data in a temporary storage area called a cache. Its main purpose is to speed up data retrieval and reduce load on underlying resources by serving repeated requests faster. Caching improves system performance and user experience by minimizing access times and server workload.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/caching-what-it-is-purpose/)

<sub>Asked at: Amazon · Topic: technical</sub>

### What is Exchange Online?

Exchange Online is a cloud-based email and calendaring service that is part of the Microsoft Office 365 suite. It enables users to access email, calendars, and contacts from any internet-connected device. Key features include shared calendars, contact management, and automatic replies for out-of-office notifications.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/what-is-exchange-online/)

<sub>Asked at: Google · Topic: technical</sub>

### What is the difference between NoSQL and SQL?

SQL databases are relational and use structured schemas with tables and columns, ideal for complex queries and data integrity. NoSQL databases offer flexible schemas for unstructured data and are designed for scalability and high performance, making them suitable for big data and real-time applications.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/nosql-vs-sql-differences/)

<sub>Asked at: Amazon, Apple, Walmart Labs · Topic: technical</sub>

### What is the functionality of Google Docs?

Google Docs is a web-based word processor that allows users to create, edit, and share documents online. It supports real-time collaboration, automatic saving to the cloud, and flexible sharing permissions. Users can access documents from any device with internet access, making teamwork and document management efficient.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/google-docs-functionality-explained/)

<sub>Asked at: Google · Topic: technical</sub>

### What is the functioning of an Android application?

An Android application is built using the Android SDK with Java or Kotlin, organized into components like activities and services. The AndroidManifest.xml defines these components and required permissions. The app runs on the Android Runtime, which manages its lifecycle from launch to termination, ensuring efficient resource use.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/android-application-functioning/)

<sub>Asked at: Google · Topic: technical</sub>

### What is the process behind an HTTP request?

An HTTP request starts when a client, like a browser, sends a request to a server for a resource. The server processes the request and responds with a status code, headers, and possibly a body. The client then interprets this response and displays the result to the user. This cycle is fundamental to web communication.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/http-request-process-explained/)

<sub>Asked at: Better.com · Topic: technical</sub>

### What is the process for creating metrics for a project?

To create metrics for a project, I start by aligning them with the project's objectives and key deliverables. I identify relevant KPIs, define clear measurement methods, and set up regular tracking and review processes. I also involve stakeholders to ensure the chosen metrics are meaningful and actionable for guiding project progress.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/creating-metrics-for-projects/)

<sub>Asked at: Google · Topic: technical</sub>

### What is the purpose of a Weibull distribution?

The Weibull distribution is a flexible probability distribution used to model lifetimes, failure rates, and time-to-event data. It is widely applied in reliability engineering, survival analysis, and weather forecasting due to its ability to represent various data shapes by adjusting its parameters.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/weibull-distribution-purpose/)

<sub>Asked at: Google · Topic: technical</sub>

### What is the storage requirement for offline maps?

The storage needed for offline maps depends on the area covered, map detail, and file format. High-detail maps or larger regions require more space, while compressed formats reduce size. Storage can range from a few megabytes for simple maps to several gigabytes for detailed, extensive coverage.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/offline-maps-storage-requirements/)

<sub>Asked at: Google · Topic: technical</sub>

### What is your most significant technical skill?

My most significant technical skill is in designing and deploying scalable cloud architectures using AWS and Azure. I have led multiple projects that improved system reliability and reduced costs by leveraging automation and best practices. My certifications in both platforms further demonstrate my expertise and commitment to staying current with evolving technologies.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/most-significant-technical-skill/)

<sub>Asked at: Yelp · Topic: technical</sub>

### What Is Your Top Priority in a Data Center?

My top priority in a data center is ensuring high reliability and uptime through robust infrastructure and redundancy. This includes reliable power, cooling, and network systems, as well as comprehensive disaster recovery plans. Consistent monitoring and proactive maintenance are key to minimizing downtime and maintaining service availability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/data-center-top-priority/)

<sub>Asked at: Google · Topic: technical</sub>

### What occurs when you visit a website?

When you visit a website, your browser performs a DNS lookup to find the server's IP address, establishes a TCP connection, and sends an HTTP or HTTPS request. The server responds with the website's content, which the browser renders by loading HTML, CSS, JavaScript, and other resources.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/what-happens-when-visiting-website/)

<sub>Asked at: Blend, Google, LinkedIn, Microsoft, Ramp · Topic: technical</sub>

### What Should a Self-Driving Car Do After an Accident?

After an accident, the self-driving car should immediately stop, activate hazard lights, assess damage, and notify emergency services and relevant authorities. It should collect and store sensor data for later analysis and, if safe, move to a secure location to avoid obstructing traffic. Legal and safety protocols must be followed throughout.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/self-driving-car-accident-algorithm/)

<sub>Asked at: Google · Topic: technical</sub>

### What steps would you take to address a latency issue?

To address a latency issue, I would first use network monitoring and diagnostic tools to identify the source, such as congestion or hardware faults. Then, I would optimize configurations, update firmware, and consider solutions like bandwidth management or implementing a CDN. Regular audits and proactive monitoring help prevent future issues.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/address-latency-issues-technical/)

<sub>Asked at: Google · Topic: technical</sub>

### What strategies do you use to manage interference?

I manage interference by prioritizing tasks based on urgency and impact, using tools like task lists and project management software to stay organized. I communicate clearly with my team about interruptions and adjust my schedule as needed. This helps me stay focused and ensures deadlines are met despite unexpected distractions.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/manage-interference-strategies/)

<sub>Asked at: Tinder · Topic: technical</sub>

### What technical input have you provided to a project?

I contributed to a cloud migration project by designing the data transfer pipeline using AWS services, ensuring secure and efficient data flow. I automated deployment with Terraform, reducing manual errors and speeding up releases. These technical decisions led to a 30% drop in downtime and improved scalability for the application.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technical-input-project-contribution/)

<sub>Asked at: Amazon, Google, Infosys · Topic: technical</sub>

### What Would You Advise a CIO About Cloud Migration?

Begin with a comprehensive assessment of current systems to determine the best-fit cloud model. Develop a phased migration plan that prioritizes security, cost management, and minimal business disruption. Engage stakeholders early and invest in staff training to ensure a smooth transition and long-term cloud success.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/cio-cloud-migration-recommendations/)

<sub>Asked at: JP Morgan Chase · Topic: technical</sub>

### What Would You Do If Amazon.com Loads Slowly?

First, I would check my internet connection and try loading other sites. If the issue persists, I would use browser developer tools and speed test sites to analyze whether the slowdown is client-side or server-side, then suggest optimizations like reducing resource size, optimizing server response, or using a CDN.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/amazon-loading-issues-troubleshooting/)

<sub>Asked at: Blend · Topic: technical</sub>

### When would you suggest choosing Azure over AWS?

I would suggest choosing Azure over AWS when an organization is heavily invested in Microsoft technologies, such as Active Directory, Office 365, or .NET applications. Azure offers seamless integration with these tools and provides a consistent environment for Windows workloads. This can simplify management and reduce operational overhead.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/azure-vs-aws-when-to-choose/)

<sub>Asked at: JP Morgan Chase · Topic: technical</sub>

### Which Data Describes a Product Recommendation Engine?

Key data points for a product recommendation engine include user behavior data like clicks, purchases, and browsing history, as well as product attributes such as category, price, and ratings. Incorporating user demographics and session data can further refine recommendations and improve personalization.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/product-recommendation-engine-data-points/)

<sub>Asked at: Shopify · Topic: technical</sub>

### Why Do Tinder Subscription Renewals Vary Month to Month?

Tinder subscription renewals vary month to month due to seasonality, marketing campaigns, and external factors like economic changes. Peaks often occur during times like January, when user engagement is high, while promotions or discounts can also drive renewals. Competition and broader market trends may cause fluctuations as well.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/tinder-subscription-renewal-variability/)

<sub>Asked at: Tinder · Topic: technical</sub>

### Why Does Video Compress Better Than Still Images?

Video can be compressed more than still images because consecutive frames often contain similar information, allowing for interframe or delta compression. Only the changes between frames are stored, reducing redundancy. Additionally, both video and audio streams can be compressed separately using specialized techniques for each type of data.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/video-compression-vs-still-image/)

<sub>Asked at: Google · Topic: technical</sub>

### Why Is Gmail Search Slower Than Google Search?

Gmail search is slower than Google search because it must index and search personal, private data like emails and attachments, which are stored separately for each user and require strict privacy controls. Google search, meanwhile, is optimized for speed and relevance across public web content using massive, shared infrastructure.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/gmail-search-vs-google-search/)

<sub>Asked at: Google · Topic: technical</sub>

### Wide vs Narrow Dependencies in Apache Spark

Narrow dependencies in Apache Spark mean each child partition depends on a single parent partition, enabling efficient pipelining without shuffling. Wide dependencies require child partitions to depend on multiple parent partitions, causing data shuffling across the network, which can impact performance due to increased network traffic.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/apache-spark-wide-narrow-dependencies/)

### Write a Function That Builds a Pivot Table

To build a pivot table-ready format, use a function that takes structured data and applies a reshaping operation like pandas melt. This transforms the data so each row represents a single observation, making it easy to aggregate and analyze in a pivot table. This method is flexible for various data structures.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/function-structured-data-pivot-table/)

### Write a Test Plan for Apple AirPods

To test Apple AirPods, I would design a plan covering Bluetooth connectivity, audio quality, battery life, touch controls, and physical durability. The plan would include objectives, scope, test cases for each feature, and both positive and negative scenarios. Results would be documented and retested to ensure product reliability.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/test-plan-apple-airpods/)

<sub>Asked at: Apple · Topic: technical</sub>

### XPath: Single Slash vs Double Slash

In XPath, a single forward slash selects nodes starting from the root node and follows a direct path. A double forward slash selects nodes anywhere in the document, regardless of their location in the hierarchy. Use a single slash for exact paths, and a double slash for searching nodes throughout the XML structure.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/xpath-single-double-slash-difference/)

### Your Product's Tech Stack and Its Tradeoffs

Our product uses React for the frontend due to its component reusability and strong ecosystem, Node.js for a scalable backend, and MongoDB for flexible data storage. We chose these for rapid development and scalability, but trade-offs include managing asynchronous code complexity and MongoDB's limitations with complex transactions.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/technical-stack-trade-offs-motorola/)

<sub>Asked at: Motorola · Topic: technical</sub>

### YouTube Had an Outage: What Could Have Caused It?

A YouTube outage could result from server overload due to unexpected traffic spikes or from software bugs introduced during updates. Infrastructure failures, such as issues with global load balancers or storage systems, can also cause disruptions. Security incidents or human errors during deployment are additional possible causes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/youtube-outage-contributing-factors/)

<sub>Asked at: Google, Youtube · Topic: technical</sub>
