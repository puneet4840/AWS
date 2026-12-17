# Persistent Data Store for ECS Tasks

AWS ECS (Amazon Elastic Container Service) mein containers by default ephemeral (temporary) hote hain. Iska matlab hai ki jab koi container crash hota hai, stop hota hai, ya naya version deploy hota hai, toh us container ke andar likha gaya saara local data hamesha ke liye delete ho jaata hai.

Is problem ko solve karne aur data ko hamesha safe rakhne ke liye ECS mein Persistent Data Store (Storage Volumes) ka concept use hota hai. Isse aapka data container ki lifecycle se alag ek external storage par save hota hai, taaki container band hone ya naya container start hone par bhi wahi purana data wapas mil sake.

<br>

AWS ECS mein data store aur persistence ko handle karne ke **4** mukhya tarike hain, jinhe basic se lekar poori technical detail mein neeche samjhaya gaya hai:

### 1. Amazon EFS (Elastic File System) — Best Persistent Storage

Amazon EFS AWS ka ek fully managed, serverless network file system (NFS) hai. Jab aapko apna data containers ke restart hone ke baad bhi safe rakhna ho, toh EFS ECS ke saath sabse zyada use hone wala aur sabse powerful storage option hai.

- **Kaise Kaam Karta Hai**: Aap ek EFS file system banate hain aur use apni ECS Task Definition mein ek Volume ke roop mein define karte hain. Phir aap container ke andar ek specific folder path (jaise ```/mnt/data``` ya ```/app/uploads```) ko is EFS volume ke saath Mount kar dete hain.
- **Container Restart ke Baad Bhi Data Safe**: Jab aapka application ```/app/uploads``` folder mein koi file save karta hai, toh woh actually container ke andar nahi balki seedha Amazon EFS par likhi jaati hai. Agar woh task crash ho jaaye aur ECS ek naya task start kare, toh naya container bhi usi EFS volume se connect hoga aur use saari purani files waisi hi mil jayengi.
- **Multi-Container aur Multi-Task Sharing**: EFS ki sabse badi khaasiyat yeh hai ki ek hi EFS file system ko ek saath hundreds of ECS Tasks (chahe woh alag-alag Availability Zones mein chal rahe hon) ek hi samay par read aur write kar sakte hain. Yeh Content Management Systems (jaise WordPress), shared media storage, aur machine learning models ke liye best hai.
- **Fargate aur EC2 Dono Mein Support**: EFS ko aap bina kisi extra server setup ke AWS Fargate aur Amazon EC2 dono launch types ke saath aasani se use kar sakte hain.
- **Security aur Access Points**: EFS mein aap EFS Access Points aur IAM Authorization laga sakte hain, jisse yeh ensure hota hai ki har ECS Task sirf apne hi folder ko access kar sake aur doosre task ka data na dekh sake. Transit mein data encrypt karne ke liye TLS encryption bhi on ki ja sakti hai.

<br>

### 2. Amazon EBS (Elastic Block Store) — High-Performance Single-Task Storage

Amazon EBS ek high-speed block-level storage volume (hard drive ki tarah) hai. Jahan EFS ek shared network drive hai, wahin EBS ek dedicated, ultra-fast disk hoti hai jo ek samay par sirf ek hi task se jud sakti hai.

- **Kab Use Kiya Jaata Hai**: Jab aapke container ko bohot zyada IOPS (Input/Output Operations Per Second) aur low-latency disk speed chahiye hoti hai—jaise containerized databases (PostgreSQL, MySQL), Redis cache, ya heavy data processing jobs—tab EFS ki jagah EBS ka istemal hota hai.
- **Fargate ke Saath Direct EBS Integration**: Pehle EBS sirf EC2 launch type mein hi use ho paata tha, lekin ab AWS ECS aapko Task Definition ke andar hi configure karne deta hai ki task launch hote hi ek naya EBS volume automatically create ho aur task se attach ho jaaye.
- **Lifecycle Management**: EBS volumes mein aap set kar sakte hain ki task stop hone par EBS volume delete ho jaaye ya Persist rahe. Agar aap persist option chunte hain ya snapshot lete hain, toh data safe rehta hai.
- **Ek Limitation (Single Attachment)**: EFS ke opposite, ek EBS volume ek hi Availability Zone (AZ) mein rehta hai aur ek samay par sirf ek single ECS Task se hi attach ho sakta hai. Aap ek hi EBS volume ko 5 alag-alag tasks mein ek saath share nahi kar sakte.

<br>

### 3. Bind Mounts (Host Server Storage — Sirf EC2 Launch Type ke Liye)

Jab aap Amazon EC2 Launch Type use karte hain, toh aapke containers ek underlying EC2 virtual machine par chal rahe hote hain. Bind Mount ka matlab hai ki aap EC2 host machine ke kisi folder ko directly container ke andar ke folder se jod dete hain.

- **Kaise Kaam Karta Hai**: Maan lijiye aapke EC2 instance par ```/var/log/app``` naam ka ek folder hai. Task Definition mein Bind Mount configure karne par, container jab apne ```/app/logs``` folder mein kuch likhega, toh woh seedha EC2 instance ke ```/var/log/app``` folder mein save hoga.
- **Data Persistence ka Level**: Yahan data tab tak safe rehta hai jab tak woh specific EC2 instance zinda hai. Agar container crash hota hai aur usi EC2 instance par naya container start hota hai, toh use purana data mil jayega.
- **Bada Risk (Host Dependency)**: Agar woh EC2 instance terminate ho jaata hai ya Auto Scaling ki wajah se band ho jaata hai, toh us par rakha saara data hamesha ke liye delete ho jaayega. Iske alawa, agar ECS aapke naye task ko kisi doosre EC2 server par schedule karta hai, toh wahan purana data nahi milega. Isliye ise true cloud-native persistent storage nahi maana jaata.
- **Fargate Mein Support Nahi**: Kyunki Fargate mein aapko underlying host server ka access nahi hota, isliye Bind Mounts Fargate par kaam nahi karte.

<br>

### 4. Ephemeral Storage (Temporary Scratch Space — Non-Persistent)

Yeh samajhna bhi bohot zaroori hai ki jo storage persistent nahi hota, woh ECS mein kaise kaam karta hai. Har ECS Task ko by default thoda temporary local disk space milta hai jise Ephemeral Storage kehte hain.
- **Fargate Default Storage**: AWS Fargate mein har task ko by default 20 GB ka ephemeral storage free milta hai. Agar aapke application ko zyada temporary space chahiye (jaise large zip files extract karne ke liye ya video rendering ke liye), toh aap Task Definition mein ise 200 GB tak badha sakte hain.
- **Containers ke Beech Sharing**: Ek hi Task ke andar agar 2 containers chal rahe hain (jaise ek main app container aur ek sidecar log container), toh woh is ephemeral storage ko aapas mein share kar sakte hain.
- **Data Loss Guarantee**: Jaise hi Task STOPPED state mein jaata hai, yeh poora storage wipe (delete) kar diya jaata hai. Iska use kabhi bhi permanent data rakhne ke liye nahi karna chahiye.

<br>
<br>

### Task Definition Mein Storage Kaise Configure Hota Hai? (2-Step Process)

ECS mein koi bhi persistent storage (jaise EFS) jodne ke liye Task Definition ki JSON file mein do jagah configuration karni padti hai:

- **Task Level par volumes Define Karna**: Sabse pehle Task Definition ke bahari hisse mein volumes section banaya jaata hai. Yahan aap volume ko ek logical naam dete hain (jaise "name": "my-efs-volume") aur uska source (jaise EFS File System ID fs-12345678) batate hain.
- **Container Level par mountPoints Define Karna**: Uske baad containerDefinitions ke andar mountPoints section mein aap batate hain ki upar banaya gaya ```"my-efs-volume"``` container ke andar kis path (```"containerPath"```: ```"/usr/share/nginx/html"```) par dikhna chahiye, aur container ke paas us par write karne ki permission hai ya sirf readOnly hai.

<br>

### Cloud Best Practice (Architecture Tip)

Modern cloud architecture mein koshish ki jaati hai ki containers ko jitna ho sake stateless rakha jaaye.

- Agar aapko structured data (tables, user records) save karna hai, toh container mein storage lagane ke bajay Amazon RDS (MySQL/PostgreSQL) ya Amazon DynamoDB use karein.
- Agar aapko images, videos, PDFs, ya backups save karne hain, toh EFS mount karne ke bajay seedha application code se Amazon S3 bucket mein upload karein.
- Amazon EFS ya EBS ka istemal tabhi karein jab aapka application legacy ho aur use local file system path (jaise /var/data/file.txt) ki zaroorat hi ho.
