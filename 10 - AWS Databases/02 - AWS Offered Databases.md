# AWS Offered Databases

### AWS Managed Databases ka Fayda Kya Hai?

Agar aap EC2 instance par khud MySQL ya MongoDB install karte hain, toh aapko OS patching, database upgrades, daily backups, failover setup, aur hardware scaling khud karni padti hai.

Lekin jab aap AWS Managed Database Services use karte hain, toh AWS yeh saara administrative kaam automatically karta hai—aapko sirf ek database endpoint milta hai aur aap seedha apni application connect karke data store karna shuru kar dete hain.

AWS ki philosophy hai "Purpose-Built Databases"—yani ek hi database mein har tarah ka data thunsne ke bajaye, jis tarah ka data ho, waisa database chuno.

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
