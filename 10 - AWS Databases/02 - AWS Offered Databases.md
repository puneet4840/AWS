# AWS Offered Databases

### AWS Managed Databases ka Fayda Kya Hai?

Agar aap EC2 instance par khud MySQL ya MongoDB install karte hain, toh aapko OS patching, database upgrades, daily backups, failover setup, aur hardware scaling khud karni padti hai.

Lekin jab aap AWS Managed Database Services use karte hain, toh AWS yeh saara administrative kaam automatically karta hai—aapko sirf ek database endpoint milta hai aur aap seedha apni application connect karke data store karna shuru kar dete hain.

AWS ki philosophy hai "Purpose-Built Databases"—yani ek hi database mein har tarah ka data thunsne ke bajaye, jis tarah ka data ho, waisa database chuno.

<br>
<br>

<img src="https://drive.google.com/uc?export=view&id=1acVPYSMaKp3dSFNWPWqwxfbZ8G1v6WIH" width="800" height="430">

<img src="https://drive.google.com/uc?export=view&id=1qr2AiodA64RggtgwW9RlelNtKZ86BI7r" width="800" height="430">

<br>
<br>

### AWS Database Types aur Unki Actual Services

AWS par har tarah ke workload aur data pattern ke liye ek specialized database service bani hai—jise AWS "Purpose-Built Databases" kehta hai. Ek hi database (jaise sirf MySQL) ko har kaam ke liye zabardasti use karne ke bajay, AWS aapko 8 alag-alag categories deta hai taaki aapki application ko best speed, scale, aur cost mil sake.

### Category 1: Relational Databases (SQL) — "Structured aur Transactional Data"

Jab aapka data tables (rows & columns) mein fit hota hai, tables aapas mein judi hoti hain, aur aapko 100% ACID compliance (jaise banking transactions) chahiye hota hai, tab aap Relational Databases chunte hain.

**1. Amazon RDS (Relational Database Service)**:

Yeh AWS ki sabse popular relational database service hai. Yeh AWS ki ek managed wrapper service hai. Isme AWS koi naya database nahi banata, balki duniya ke popular aur bharosemand database engines ko aapke liye ek managed server par install aur maintain karke deta hai.

Supported Engines (7 Options): MySQL, PostgreSQL, MariaDB, Oracle, Microsoft SQL Server, IBM Db2, aur RDS Custom (jahan aapko OS access bhi milta hai).

Iske 3 Sabse Bade Features:
- **Multi-AZ Deployment (High Availability)**: Jab aap Multi-AZ on karte hain, toh AWS aapke primary database ki ek exact synchronous copy (Standby) kisi doosre data center (Availability Zone) mein banata hai. Agar primary server crash ho gaya ya power chali gayi, toh AWS 30-60 seconds mein automatic DNS badal kar standby ko main database bana deta hai.
- **Read Replicas (Read Speed Badhane Ke Liye)**: Agar aapki website par data likhne (Write) wale kam hain lekin padhne (Read) wale lakhon log hain (jaise news website ya blog), toh aap 15 tak Read Replicas bana sakte hain. Saara read traffic in replicas par chala jaata hai aur main database free rehta hai.
- **Automated Backups & Point-in-Time Recovery (PITR)**: Agar kisi developer ne galti se DELETE FROM users chala diya, toh aap database ko thik 5 minute pehle ki halat mein restore kar sakte hain.

Use Case: Traditional web apps, ERP/CRM systems, aur e-commerce websites.

<br>

**2. Amazon Aurora**:

Yeh AWS ka khud ka banaya hua Cloud-Native Relational Database hai. Bahar se yeh bilkul MySQL ya PostgreSQL jaisa dikhta hai (100% compatible, yani aapka purana MySQL/Postgres code bina badle is par chalega), lekin andar se AWS ne iska storage aur network engine poori tarah naye sire se likha hai.

Yeh standard MySQL se 5 guna aur standard PostgreSQL se 3 guna zyada fast hota hai, jabki commercial databases (jaise Oracle) ke muqable iski cost 1/10th hoti hai.

Yeh RDS MySQL/Postgres se itna fast kyun hai?
- Standard RDS mein compute (CPU/RAM) aur storage (EBS disk) ek hi server se jude hote hain.
- Aurora mein AWS ne Compute ko Storage se bilkul alag kar diya hai. Aurora ka storage layer ek distributed cloud storage system hai jo apne aap 10 GB se badhkar 128 TB tak scale hota hai (aapko pehle se storage size batane ki zaroorat nahi).
- Yeh aapke data ki 6 copies banata hai aur unhe 3 alag-alag Availability Zones (AZs) mein rakhta hai.

**Variants**: Isme Aurora Serverless (traffic ke hisaab se apne aap scale up/down aur zero tak scale hota hai) aur Aurora DSQL (distributed SQL) jaise modern options bhi aate hain.

<br>
<br>

### Category 2: Key-Value Databases (NoSQL) — "Extreme Scale aur Millisecond Speed"

Jab aapko ultra-fast speed (single-digit millisecond latency) aur unlimited scale chahiye ho, aur data simple Key-Value (jaise UserID: 101 -> {Name: "Rahul", Cart: [...]}) ke roop mein ho. To aap NoSQL database use karte ho.

**Amazon DynamoDB**:

Yeh AWS ka flagship, 100% Serverless NoSQL key-value aur document database hai. Isme koi server, instance size, CPU, ya RAM select nahi karni padti. Aap bas ek table banate hain aur data daalna shuru kar dete hain.

**Yeh kaise kaam karta hai?** Har item ke paas ek Partition Key (jaise User_ID) hoti hai. DynamoDB us key par ek hash function chalata hai aur turant pata laga leta hai ki duniya ke kis server par woh data rakha hai. Isliye chahe table mein 100 rows hon ya 100 crore rows, data nikalne mein hamesha single-digit millisecond (1 se 5 ms) hi lagte hain.

Khaas Features:
- **On-Demand Scaling**: Amazon.com khud apni Prime Day sale par DynamoDB use karta hai, jahan har second 10 crore (100 million) se zyada requests aati hain—aur yeh bina ruke chalta hai.
- **Global Tables**: Ek click mein aapka table Mumbai, US, aur London ke regions mein sync ho jaata hai. London ka user London ke server se data padhega aur Mumbai ka Mumbai se.
- **DAX (DynamoDB Accelerator)**: Ek built-in in-memory cache jo response time ko milliseconds se ghata kar microseconds mein le aata hai.

**Use Case**: Shopping carts, user session storage, mobile app backends, leaderboards, aur real-time bidding systems.

<br>
<br>

### Category 3: In-Memory Databases — "Microsecond Speed (RAM Ki Taqat)"

SSD (Solid State Drive) kitni bhi fast kyun na ho, RAM (Memory) usse hazaron guna zyada fast hoti hai. Jab aapko microseconds mein jawab chahiye hota hai, tab data ko disk ke bajay RAM mein rakha jaata hai. Jab apko data itni speed se access karna hota hai to aap In-Memory Database use karte ho.

Hard disk ya SSD se data padhne mein milliseconds lagte hain, lekin RAM (Memory) se data padhne mein microseconds (1 millisecond ka bhi hazaarva hissa) lagte hain.

**1. Amazon ElastiCache**:

Yeh ek fully managed in-memory caching service hai jo open-source Valkey, Redis, aur Memcached engines chalati hai.

**Kaise kaam karta hai (Caching Pattern)**:
- Maan lijiye ek cricket match ka live score lakho log baar-baar refresh kar rahe hain. Agar har refresh par query main database (RDS) par jayegi, toh RDS crash ho jayega. Isliye live score ko ElastiCache (RAM) mein save kar diya jaata hai. Ab croreon requests RAM se hi jawab lekar wapas chali jaati hain, aur main database bilkul safe rehta hai.

**Limitation**: Kyunki data RAM mein rehta hai, isliye iska primary kaam Caching hai—yeh aapka main permanent database nahi hota.

<br>

**2. Amazon MemoryDB**:

ElastiCache ek cache hai (agar server restart ho toh RAM ka data ud sakta hai). Developers chahte the ki unhe Redis/Valkey jaisi microsecond speed mile, lekin agar server restart ho toh data loss na ho (Durability). Isi ke liye AWS ne MemoryDB banaya.

**Yeh ElastiCache se alag kaise hai?** MemoryDB aapke data ko RAM mein toh rakhta hi hai (taaki read speed microseconds mein rahe), lekin jab bhi koi naya data likha jaata hai, yeh use turant ek Multi-AZ Transactional Log (disk) mein bhi save karta hai. Isse aap ise apne primary durable database ki tarah use kar sakte hain.

<br>
<br>

### Category 4: Document Databases — "JSON Format Wala Data"

Modern web aur mobile applications (React, Node.js, Python) mein data aksar JSON format mein banta aur bheja jaata hai. Us JSON ko tod kar SQL tables mein fit karne ke bajay seedha JSON ke roop mein store karna zyada aasan hota hai.

Jab aapka data semi-structured JSON documents ke roop mein ho aur har record mein alag-alag fields ho sakte hon.

**Amazon DocumentDB (with MongoDB compatibility)**:

Duniya ka sabse popular document database MongoDB hai. Amazon DocumentDB ek fully managed service hai jo MongoDB ke APIs aur drivers ke saath compatible hai. DocumentDB AWS ka khud ka database hai.

Amazon Aurora ki tarah hi, DocumentDB mein bhi compute aur storage alag-alag hote hain. Iska storage apne aap 128 TB tak scale hota hai aur 3 AZs mein 6 copies rakhta hai.

Real-World Use Cases:
- E-commerce Product Catalog: Ek shirt ke attributes alag hote hain (Size, Fabric, Collar) aur ek laptop ke alag (RAM, Processor, Battery). DocumentDB mein ek hi collection ke andar dono ke alag-alag JSON structures bina kisi dikkat ke store ho jaate hain.

<br>
<br>

### Category 5: Graph Databases — "Rishton Aur Connections Ka Jaal"

Graph Database ek aisa specialized NoSQL database hai jo data ko tables (rows aur columns) mein store karne ke bajay Nodes (Entities) aur Edges (Relationships) ke network ke roop mein store karta hai.

Agar aapke paas relational database (MySQL/PostgreSQL) hai aur aapko yeh nikalna hai ki "Rahul ke doston ke doston ne kaunse products kharide hain", toh SQL mein aapko 4 se 5 tables par heavy JOIN queries lagani padengi. Jaise-jaise data badhta hai, yeh JOIN operations bahut slow ho jaate hain.
Graph database mein har Node ke paas apne padosi Nodes ka direct pointer pehle se store hota hai (Index-Free Adjacency). Isliye chahe database mein 10 crore records hon, database bina kisi JOIN ke milliseconds mein ek node se doosre node par jump karke deep connections nikal leta hai.

AWS mein ye database Neptune hota hai.

**Amazon Neptune**:

Yeh ek fully managed graph database hai jo billions of relationships ko store aur milliseconds mein query kar sakta hai.

**SQL isme fail kyun hota hai?** Maan lijiye LinkedIn par aapko check karna hai ki "Aapke 3rd-degree connection mein kaun-kaun Google mein kaam karta hai aur IIT Delhi se padha hai?" SQL mein iske liye ek hi table par 4-5 baar self-JOIN lagana padega, jo data badhne par ghanton le sakta hai. Neptune mein har connection ek direct pointer ki tarah juda hota hai, isliye yeh query turant chalti hai.

**Real-World Use Cases**:
- Fraud Detection: Banking mein check karna ki kya 50 alag-alag accounts ek hi phone number, IP address, ya device ID se jude hue hain (fraud ring pakadna).
- Social Networking & Recommendation Engines: "Mutual friends" dikhana ya "Jo log yeh movie pasand karte hain, unhone yeh bhi dekhi".

<br>
<br>

### Category 6: Time-Series Databases — "Waqt Ke Saath Badalta Data"

Aajkal har jagah sensors (IoT), servers, aur apps lagatar har second apna status bhej rahe hain. Is data ki khaasiyat yeh hoti hai ki isme Timestamp sabse main cheez hoti hai, aur purana data kabhi update nahi hota—bas naya data judta jaata hai (Append-only). Jo data time ke saath badh rha hai usko store karne ke liye Time-Series database ka use kiya jata hai.

Time-series data woh data hai jo waqt (time) ke saath continuously record hota rehta hai aur isme purane records ko update nahi kiya jata—sirf naye records append (add) hote rehte hain. Har record mein 3 main cheezein hoti hain:
- Timestamp: Exact waqt jab event hua.
- Dimensions (Metadata): Woh attributes jo device ya source ko describe karte hain (jaise region: "ap-south-1", device_id: "sensor-402", server_name: "web-prod-01").
- Measures (Values): Asli value jo waqt ke saath badalti rehti hai (jaise temperature: 34.5, cpu_utilization: 78.2, stock_price: 1450.00).

**Amazon Timestream**:

Yeh ek serverless time-series database service hai. AWS ne khaas taur par un applications ke liye banaya hai jo lagatar time-stamped data (jaise IoT sensors, DevOps metrics, aur real-time analytics) generate karti hain. Normal databases (jaise RDS ya DynamoDB) ke mukable, yeh trillions of events per day ko 1,000 guna zyada fast aur 1/10th cost par store aur analyze kar sakta hai.

**Smart Storage Tiering**: Timestream mein do layers hoti hain:
- Memory Store: Naya data (jaise pichle 24 ghante ka data) super-fast memory mein rehta hai taaki live dashboards turant update hon.
- Magnetic Store: Jaise hi data purana hota hai (jaise 7 din purana), Timestream bina aapke kuch kiye use saste magnetic storage mein shift kar deta hai, jisse cost bohot kam aati hai, jahan se historical trends nikale ja sakte hain.

**Real-World Use Cases**: DevOps server monitoring (CPU/RAM graphs), factory machines ke temperature sensors, connected cars ka telemetry data, aur stock market price charts.

<br>
<br>

### Category 7: Wide-Column Databases — "Massive Scale Par Flexible Tables"

Wide-Column Database (jise Column-Family Store bhi kehte hain) ek type ka NoSQL database hai jo data ko relational tables (MySQL/PostgreSQL) ki tarah fixed rows aur columns mein store karne ke bajay flexible Column Families mein store karta hai. Isme dikhne mein toh rows aur columns hi hote hain, lekin iska sabse bada difference yeh hai ki har ek row ke andar alag-alag columns ho sakte hain, aur aapko pehle se fixed schema define karne ki zaroorat nahi hoti.

Jab aapko tables jaisa structure chahiye ho, lekin har row mein alag-alag columns ho sakte hon aur write speed bahut high chahiye ho. To aap wide-column database use karte ho.

**Relational Database vs Wide-Column Database (Asli Farq)**:
- Relational Database (SQL): Agar aap ek Users table banate hain jisme 10 columns hain, toh har user row ke liye woh 10 columns reserve honge—chahe kisi user ke paas sirf 2 columns ka hi data ho (baaki 8 columns NULL space gherenge).
- Wide-Column Database (NoSQL): Isme har row ki apni ek unique Row Key hoti hai, aur us row ke andar sirf wahi columns store hote hain jinka data available hai. Ek row mein 5 columns ho sakte hain, toh doosri row mein 500 columns bhi ho sakte hain—bina kisi NULL storage waste ke.

**Amazon Keyspaces (for Apache Cassandra)**:

Yeh open-source Apache Cassandra par aadharit ek serverless database service hai. Cassandra ko Facebook ne banaya tha aur Apple, Netflix jaise companies ise petabytes data ke liye use karti hain.

Cassandra ko khud manage karna aur uske clusters ko tune karna bahut mushkil hota hai. Amazon Keyspaces mein aapko koi server manage nahi karna padta—yeh serverless hai aur per-request basis par scale hota hai.

**Real-World Use Cases**: Telecom companies ke call/SMS logs, fleet management (lakho delivery trucks ki har 5 second ki GPS location), aur industrial IoT data.

<br>
<br>

### Category 8: Data Warehouse (OLAP) — "Big Data Analytics Aur Business Intelligence"

Upar ki 7 categories OLTP (apps ko live chalane) ke liye thin. Yeh 8th category OLAP (company ke saalo purane data par deep business analysis karne) ke liye hai.

Data Warehouse (OLAP) ek central analytical database system hai jo alag-alag sources se aane wale massive historical data ko ikattha karke us par complex reporting aur business intelligence (BI) queries chalane ke liye banaya jata hai. AWS iske liye Amazon Redshift service deta hai.

Normal databases (jaise RDS ya DynamoDB) OLTP (Online Transaction Processing) ke liye bane hote hain—jaise ek user ka order save karna ya account balance update karna. Lekin agar aap us live database par pichle 5 saal ke 50 crore orders ka analysis chalayenge, toh live app slow ya crash ho jayegi. Isliye companies apne alag-alag databases (RDS, CRM, mobile app logs, S3 files) se data nikal kar (ETL - Extract, Transform, Load process ke zariye) ek central Data Warehouse mein dalti hain.

**Amazon Redshift**:

Amazon Redshift AWS ka fully managed, petabyte-scale cloud data warehouse hai jo standard PostgreSQL-based SQL queries ko support karta hai. Iski speed normal SQL databases ke mukable 10x se 100x zyada hoti hai.

**Yeh RDS se alag kaise hai?**:
- RDS Row-oriented hota hai (ek user ki poori detail ek saath padhne ke liye).
- Redshift Column-oriented hota hai aur MPP (Massively Parallel Processing) architecture par chalta hai. Jab aap 500 crore rows par SELECT SUM(sales) FROM orders WHERE year = 2026 chalate hain, toh Redshift is kaam ko 10, 20, ya 50 compute nodes mein baant deta hai aur sirf sales aur year columns ko scan karke seconds mein jawab de deta hai.

**Redshift Spectrum**: Is feature se aap bina data ko Redshift mein load kiye, seedha Amazon S3 mein rakhi exabytes files par bhi SQL queries chala sakte hain.

**Real-World Use Cases**: Company ke CEO ke liye BI Dashboards (Tableau/QuickSight par), annual revenue forecasting, aur customer behavior analysis.

<br>
<br>

### Category 9: Vector Databases — Generative AI, RAG, aur Semantic Search ki Backbone.

Jab se ChatGPT, LLMs, aur Generative AI ka daur aaya hai, tab se Vector Databases modern tech architecture ka sabse zaroori hissa ban gaye hain. Purane databases (SQL ya NoSQL) sirf exact keywords ya numbers ko match kar paate hain, lekin Vector Databases data ke asli arth (meaning aur context) ko samajhte hain.

Vector Database ek aisa database hai jo text, images, audio, ya code ke vector embeddings (numbers ki lambi lists/arrays) ko store aur index karta hai, taaki meaning (semantic similarity) ke basis par super-fast search ho sake. AWS iske liye koi ek single "VectorDB" brand nahi deta, balki apni existing aur AI-focused services mein vector search/storage deta hai—jaise Amazon OpenSearch Service, Amazon Aurora / RDS PostgreSQL (pgvector), Amazon S3 Vectors, Amazon MemoryDB, Amazon DocumentDB, aur Amazon Neptune Analytics.


**AWS Konsi Services Deta Hai?**

- **Amazon OpenSearch Service**: Amazon Bedrock ke liye AWS ka recommended vector option hai. Yeh high-throughput semantic search, metadata filtering, aur keyword + vector hybrid search ke liye strong hai.

- **Amazon Aurora PostgreSQL & RDS PostgreSQL (pgvector)**: Agar aapka relational data pehle se PostgreSQL mein hai aur aapko SQL joins/transactions ke saath embeddings rakhne hain, toh pgvector sabse practical choice hai.

- **Amazon S3 Vectors**: Object storage ke andar native vector storage aur querying deta hai—billions of vectors ke scale par cost bachane (up to 90% cost reduction claimed by AWS) aur infrequent/tiered RAG workloads ke liye kaam aata hai.

- **Amazon MemoryDB**: Ultra-low-latency, sub-millisecond/single-digit millisecond vector search aur real-time caching/recommendations ke liye.

- **Amazon DocumentDB**: MongoDB-compatible JSON documents ke saath vector similarity search chahiye toh yeh fit baithta hai.

- **Amazon Neptune Analytics**: Graph relationships + vector search (GraphRAG) ke liye, jahan context ke saath connections traverse karne hon.

- **Amazon Bedrock Knowledge Bases (Managed Layer)**: Yeh khud vector DB nahi, balki chunking, embeddings, ingestion, aur retrieval ko automate karne wali managed layer hai jo peeche Aurora, S3 Vectors, Neptune Analytics, ya external stores (jaise Pinecone) se jud sakti hai.


<br>
<br>

### AWS Databases Cheatsheet

| Category | AWS Service | Data Type / Model | Main Use Case |
| :--- | :--- | :--- | :--- |
| **1. Relational (SQL)** | **Amazon RDS** / **Aurora** | Tables (Rows & Columns) | Banking, ERP, E-commerce Orders, ACID Transactions |
| **2. Key-Value (NoSQL)** | **Amazon DynamoDB** | Key-Value & Document | Shopping Carts, Sessions, High-Scale Mobile Apps |
| **3. In-Memory** | **ElastiCache** / **MemoryDB** | Key-Value in RAM | Live Leaderboards, Caching, Microsecond Latency Apps |
| **4. Document** | **Amazon DocumentDB** | JSON Documents | Product Catalogs, CMS, User Profiles (MongoDB apps) |
| **5. Graph** | **Amazon Neptune** | Nodes & Edges (Graph) | Social Networks, Fraud Detection, Recommendations |
| **6. Time-Series** | **Amazon Timestream** | Time-stamped Events | IoT Sensors, Server Metrics, Stock Tick Data |
| **7. Wide-Column** | **Amazon Keyspaces** | Flexible Column Families | Fleet Tracking, Telecom Logs, Cassandra Workloads |
| **8. Data Warehouse** | **Amazon Redshift** | Columnar Tables (OLAP) | Big Data Analytics, BI Dashboards, Sales Reporting |
| **9. Vector Database** | **OpenSearch Serverless** / **S3 Vectors** / **Aurora (`pgvector`)** | High-Dimensional Vector Embeddings | GenAI RAG Chatbots, Semantic Search, Image Search, Recommendations |
