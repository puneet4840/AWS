# AWS Shared Responsibility for Database

AWS Shared Responsibility Model for Databases ek security aur operational framework hai jo yeh tay karta hai ki database chalate waqt AWS ki kya zimmedari hai ("Security OF the Cloud") aur customer yani aapki kya zimmedari hai ("Security IN the Cloud")—aur yeh zimmedari is baat par badalti rehti hai ki aap kaunsi database service (EC2, RDS, ya DynamoDB) use kar rahe hain.

AWS Shared Responsibility Model for Databases ka seedha matlab hai ki aapke database ki security, maintenance, aur availability ki zimmedari AWS aur aapke (Customer) beech mein kaise banti hui hai. Is model mein AWS "Security OF the Cloud" (infrastructure aur hardware ki suraksha) sambhalta hai, aur aap "Security IN the Cloud" (apne data, passwords, aur access control ki suraksha) sambhalte hain.

Sabse zaroori baat yeh hai ki yeh zimmedari (line of demarcation) fix nahi rehti—yeh is baat par badalti rehti hai ki aap kaunsa database model choose karte hain (jaise EC2 par Self-Managed DB, Amazon RDS, ya serverless Amazon DynamoDB).

<br>
<br>

### Ek Database Stack Mein Kaun-Kaun Si Layers Hoti Hain?

Zimmedari ka batwara samajhne se pehle humein yeh dekhna hoga ki ek database ko chalane ke liye neeche se upar tak kaun-kaun si layers kaam karti hain:
- **Physical Security & Facilities**: Data center ki building, CCTV cameras, security guards, fire suppression, aur bijli/cooling.
- **Hardware & Networking**: Physical servers, storage disks, network cables, routers, aur virtualization layer (Hypervisor).
- **Host Operating System (OS)**: Linux ya Windows OS, aur uske security patches.
- **Database Software / Engine**: MySQL, PostgreSQL, ya MongoDB software ki installation, version upgrades, aur performance tuning.
- **High Availability, Scaling & Backups**: Multi-AZ replication, automated backups, aur hardware fail hone par recovery.
- **Network & Firewall Configuration**: VPC, Subnets, Security Groups (kaunse IP addresses database se baat kar sakte hain), aur SSL/TLS encryption in transit.
- **Identity & Access Management (IAM / DB Users)**: Database ke usernames/passwords, IAM roles, aur permissions (kis user ko READ ya DELETE access hai).
- **Application & Data Level Security**: Aapka actual data (tables, rows), query optimization, SQL injection se bachav, aur encryption keys (KMS) ka management.

<br>
<br>

### Basic Concept — "Security OF the Cloud" vs "Security IN the Cloud"

**AWS ki Zimmedari — Security OF the Cloud**: AWS un saari cheezon ko secure aur manage karta hai jo cloud infrastructure ko chalati hain. Isme physical data centers (CCTV, security guards, biometric locks), physical servers, storage hard drives, networking cables, virtualization layer (hypervisor), aur AWS Regions/Availability Zones ki security shamil hai.

**Customer (Aapki) Zimmedari — Security IN the Cloud**: Aap jo data cloud mein dalte hain, jo databases configure karte hain, aur unhe access karne ke liye jo permissions dete hain, unki poori suraksha aapki zimmedari hai. Aapka data hamesha aapki property aur aapki zimmedari rehta hai. Data ka encryption enable karna, IAM permissions set karna, aur database ke andar users/passwords banana aapka kaam hai

**Ek Real-World Example**: Maan lijiye aapne ek bank locker liya hai. Bank ki zimmedari hai ki building mazboot ho, guards khade hon, aur koi chor locker room mein na ghus sake (Security OF the Cloud). Lekin aapke locker ki chabhi aap kisko dete hain, locker ke andar kya rakhte hain, aur aapne locker ka darwaza sahi se lock kiya ya nahi—yeh aapki zimmedari hai (Security IN the Cloud).

<br>
<br>

### Database Service Type ke Hisaab se Zimmedari Kaise Badalti Hai?

AWS par database chalane ke 3 main tarike hain, aur teeno mein AWS aur Customer ki zimmedari ka hissa alag-alag hota hai:
- Self-Managed Database on Amazon EC2 (IaaS - Infrastructure as a Service).
- Managed Relational Databases like Amazon RDS / Aurora (PaaS - Platform as a Service).
- Serverless / Abstracted Databases like Amazon DynamoDB (SaaS-like Model).

<br>

### Model 1: Self-Managed Database on Amazon EC2 (IaaS)

Jab aap ek Amazon EC2 server launch karte hain aur uspar khud MySQL, PostgreSQL, ya MongoDB install karte hain, toh aapke paas sabse zyada control hota hai—aur saath hi sabse zyada zimmedari bhi.

Is model mein aap ek EC2 server par khud ka database install karte hain to ye self-managed database model mein aata hai.

**AWS kya manage karta hai?**:
- Sirf physical data center, physical server hardware, physical network, aur virtualization layer (hypervisor).

**Customer (Aap) kya manage karte hain?**:
- **Guest Operating System (OS) Patching**: Linux/Windows OS ke security updates aur kernel patches time par install karna.
- **Database Engine Patching**: PostgreSQL ya MySQL ka version upgrade karna aur security bugs patch karna.
- **High Availability & Backups**: Khud se Master-Slave replication set karna, daily backups lena, aur server crash hone par failover handle karna.
- **Network & Firewall**: VPC Security Groups, Network ACLs, aur server ke andar iptables firewall configure karna.
- **Data Security & Access**: Database users banana, SSL/TLS certificates lagana, aur EBS volume encryption enable karna.

**Real-World Example**: Agar aapke EC2 server ke Ubuntu OS mein koi critical vulnerability aati hai aur aapne apt-get update nahi chalaya, jisse hacker server mein ghus kar database chori kar leta hai—toh yeh 100% aapki galti maani jayegi.


<br>

### Model 2: Managed Database Services — Amazon RDS / Aurora / DocumentDB / ElastiCache (PaaS)

