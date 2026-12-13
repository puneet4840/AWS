# Components of ECS

ECS par container run karne ke liye pehle iske components ko samjhna jaruri hai. Is slice mein hum ECS ke components ko samjhenge.

AWS ECS (Amazon Elastic Container Service) ek fully managed container orchestration service hai jo aapko AWS cloud par Docker containers ko aasani se run, stop, aur manage karne ki suvidha deti hai. Iske pure architecture ko samajhne ke liye iske sabhi core components (jaise Cluster, Task Definition, Task, Service, Capacity Providers, aur Container Agent) ko basic se detail mein samajhna zaroori hai.

<br>
<br>

### Sabse Pehle Basic Samajhte Hain: Container aur Orchestration Kya Hai?

Jab aap koi software ya web application banate hain, to usko chalane ke liye code ke saath-saath kuch libraries, dependencies, aur runtime environment (jaise Node.js, Python, ya Java) ki zaroorat hoti hai. Agar aap is poore package ko ek single unit mein pack kar dete hain, to usko Container kehte hain (jiske liye Docker sabse popular tool hai).

Ab sochiye, aapki ek badi application hai jisme 50 alag-alag containers chal rahe hain. Aapko ye dhyaan rakhna hai ki:
- Kaunsa container kis server par chalega?
- Agar koi container crash ho jaye to usko turant dobara kaise start kiya jayega?
- Jab website par traffic badhe to naye containers kaise add honge?

In sabhi kaamon ko automatically manage karne ke process ko Container Orchestration kehte hain, aur AWS par ye kaam AWS ECS karta hai. Ab dekhte hain ki ECS ke andar kaun-kaun se components hote hain aur wo aapas mein kaise link hote hain.

**Samasya Kya Thi**: Pehle jab aap apni E-Commerce website ka code apne laptop par likhte the, to wahan Node.js ka version 18 hota tha, kuch khaas Linux libraries hoti thin, aur ek specific folder structure hota tha. Jab aap usi code ko AWS ke server par dalte the, to wahan Node.js ka version 16 hota tha ya koi library missing hoti thi, jisse code crash ho jata tha.

**Container Kya Karta Hai**: Aap ek Dockerfile likhte hain. Yeh ek simple text file hoti hai jisme step-by-step instructions hote hain: "Ek halka Linux OS lo, usme Node.js 18 install karo, mera code copy karo, aur npm start command chalao." Jab aap is Dockerfile ko build karte hain, to ek Docker Image banti hai. Yeh image ek read-only template hoti hai jisme aapka code aur usko chalane ka poora saman band hota hai.

<br>
<br>

### Amazon ECR (Elastic Container Registry)

ECS par kuch bhi run karne se pehle aapke paas aapke application ka packaged code hona chahiye.

**Docker Image**: Aap apne application code, libraries, aur dependencies ko ek Docker Image mein pack karte hain. Yeh image ek read-only template hoti hai jisse containers bante hain. Apne CI/CD pipeline ya fir laptop par docker command ke through apne application ki ek docker image create karte hain aur AWS ECR par push karte hain.

Ab aapke laptop par aapki E-Commerce app ki Docker image ban chuki hai. Lekin AWS ke servers ko ye image kaise milegi? Aapko is image ko internet par ek aisi jagah rakhna hoga jahan se AWS isko tezi se download kar sake. Yahan **Amazon ECR** aata hai.

- **Amazon ECR (Elastic Container Registry)**: Yeh AWS ki managed Docker container registry hai. Aap apni local machine par Docker image build karke use ECR mein push karte hain. ECS jab container launch karta hai, to woh isi ECR repository se image ko pull (download) karta hai. Aap Docker Hub ya kisi private registry ka bhi use kar sakte hain, lekin ECR AWS ke saath natively aur securely integrate hota hai.
- **Image Tags aur Versioning**: Jab aap pehli baar code upload karte hain, to aap image ko ek tag dete hain, jaise v1.0 ya latest. Jab aap kal ko website mein naya feature dalenge aur nayi image banayenge, to aap usko v2.0 tag ke saath ECR mein push karenge. ECR purani aur nayi dono images ko sambhal kar rakhta hai. Agar v2.0 mein koi bug aa gaya, to aap turant ECS ko bol sakte hain ki wapas v1.0 chala do.

<br>
<br>

### ECS Cluster

ECS Cluster ek logical boundary ya group hota hai jahan aapke saare containers aur unko chalane wale compute resources ek saath rakhe jaate hain. Jab aap pehli baar ECS use karna shuru karte hain, toh sabse pehla step ek Cluster banana hota hai.

- **Logical Grouping**: Cluster apne aap mein koi physical server nahi hota. Yeh sirf ek logical container space hai jo aapke applications (jaise ek e-commerce app ka frontend, backend, aur payment service) ke compute resources ko alag-alag environments (jaise Development, Testing, aur Production) mein organize karta hai. Jaise hum Azure mein ek resource group create karte hain jiske ander humare resources bane hote hain vaise hi ECS mein cluster hota hai.
- **Compute Infrastructure**: Ek cluster ke andar aapke containers ko chalane ke liye CPU aur Memory (RAM) ki zaroorat hoti hai. Cluster in compute resources ko manage karta hai, jo do tarah ke launch types se aa sakte hain: AWS Fargate (serverless) ya Amazon EC2 instances.
- **Multi-AZ Support**: Ek single ECS cluster ek hi AWS Region ke andar multiple Availability Zones (AZs) mein faila ho sakta hai. Iska matlab hai ki agar ek data center (AZ) down bhi ho jaye, toh aapka cluster doosre AZ mein chal rahe servers par containers ko run karta rahega.
- **Empty State**: Jab aap ek naya cluster banate hain, to shuruat mein woh bilkul khaali hota hai. Usmein na koi server hota hai aur na hi koi container chal raha hota hai. Jaise-jaise aap usmein capacity providers add karte hain aur tasks launch karte hain, cluster mein resources allocate hone lagte hain.
- **Isolation aur Security**: Alag-alag teams ya projects ke liye alag-alag clusters banaye jaate hain taaki ek team ke containers doosri team ke resources ko affect na karein aur un par alag IAM permissions lagayi ja sakein.

<br>

**Compute Layer: Launch Types aur Capacity Providers**:

Cluster banane ke baad agla sawal yeh hota hai ki containers kis machine ya server par chalenge. Containers ko chalane ke liye CPU cycles aur RAM (Memory) ki zaroorat hoti hai. ECS Cluster mein apko containers run karne ke liye aapke paas do raste hain, jinhe Launch Types kaha jata hai. 
- **Amazon EC2 Launch Type**: Is model mein aap khud ke virtual servers (EC2 instances) manage karte hain. Aapko EC2 instances ko cluster ke saath register karna padta hai. In instances par ek special software install hota hai jise ECS Container Agent kehte hain. Is model mein OS patching, server scaling, aur security updates ki zimmedari aapki hoti hai, lekin aapko underlying hardware par full control milta hai.
- **AWS Fargate Launch Type**: Yeh ek serverless compute engine hai. Ismein aapko kisi bhi EC2 instance ko provision, configure, ya manage karne ki zaroorat nahi hoti. Aap sirf apne container ki CPU aur memory requirements batate hain, aur AWS backend mein khud hi infrastructure allocate karke aapke container ko run kar deta hai.

- **Capacity Providers**: Yeh ek advanced mechanism hai jo decide karta hai ki aapke containers kis infrastructure par aur kis ratio mein chalenge. Example ke taur par, aap ek Capacity Provider strategy set kar sakte hain jismein 70% tasks Fargate Spot (saste instances) par chalein aur 30% tasks regular Fargate par chalein, taaki cost optimization aur high availability dono bani rahein.
  - Sochiye aapne EC2 Launch Type chuna aur 2 servers lagaye. Ab aapke paas traffic badha aur aapko 10 containers aur chalane hain, lekin un 2 servers ki RAM full ho chuki hai. Yahan Capacity Provider kaam aata hai.
  - Capacity Provider aapke ECS Cluster ko ek EC2 Auto Scaling Group (ASG) se link kar deta hai. Jaise hi ECS Control Plane dekhta hai ki naye containers ke liye RAM kam pad rahi hai, Capacity Provider turant Auto Scaling Group ko signal bhejta hai, aur 1-2 minute mein naye EC2 servers automatically ban kar cluster mein jud jate hain.
  - Fargate ke case mein bhi Capacity Providers hote hain (FARGATE aur FARGATE_SPOT), jinki madad se aap decide kar sakte hain ki aapke 20% containers normal Fargate par chalein aur 80% containers saste Fargate Spot par chalein taaki bill 70% tak kam ho jaye.
 
<br>
<br>

### Task Definition

Task Definition ek JSON format ki configuration file hoti hai jo ECS ko batati hai ki aapka application kaise chalega. Matlab ye ek JSON file hoti hai jisme hum container ki saari information dete hain.

Task Definition mein aap niche di gayi information likhte hain.

- **Container Specifications**: Isme aap batate hain ki ek single unit mein kitne containers chalenge (ek task definition mein 1 se lekar 10 containers tak ho sakte hain). Har container ke liye kaun si Docker image (ECR URL) use karni hai, yeh bhi yahin likha hota hai.
- **CPU aur Memory Allocation**: Aapko yahan define karna hota hai ki poore Task ko aur uske andar ke har individual container ko kitna CPU (vCPU) aur kitni Memory (MB ya GB) chahiye.
- **Networking aur Port Mapping**: Yeh batata hai ki container ka kaun sa port (jaise port 80 ya 8080) host machine ya network ke kis port se map hoga taaki bahar se traffic container tak pahunch sake.
- **Environment Variables aur Secrets**: Application ko chalane ke liye jo configuration values (jaise database URL) ya passwords chahiye hote hain, unhe environment variables ke roop mein ya AWS Secrets Manager se link karke yahin define kiya jaata hai.
- **Storage Volumes aur Logging**: Agar container ko koi data save karna hai, toh kaun sa storage volume attach hoga, aur container ke logs AWS CloudWatch mein kahan jayenge, yeh sab Task Definition mein set hota hai.
- **Task Roles (IAM)**: Isme do tarah ke IAM roles hote hain. Pehla Task Execution Role, jo ECS agent ko ECR se image pull karne aur CloudWatch mein logs bhejne ki permission deta hai. Doosra Task Role, jo aapke container ke andar chal rahe application code ko doosri AWS services (jaise S3 bucket ya DynamoDB) access karne ki permission deta hai.

Jab aap Task Definition ke upar click karke "Run Task" dabate hain, to ECS cluster task definition ko read karta hai aur iske according container start kar deta hai.

<br>
<br>

### ECS Task (Running Instance)

Jab aap apni Task Definition (blueprint) ko cluster ke andar run karte hain, toh jo actual running instance banta hai, use ECS Task kehte hain.

ECS Task ek running instance hota hai task definition ka. Is task ko ek tarah se hum container bhi keh sakte hain kyuki task run hone par uske ander ek container run ho jata hai.

**Kaise Kaam Karta Hai**: Task ECS ki sabse chhoti execution unit hai (bilkul Kubernetes ke "Pod" ki tarah). Agar aapke Task Definition mein 2 containers defined hain, toh ek Task run hone par woh dono containers ek hi machine par ek saath start honge aur unka lifecycle ek saath rahega—agar ek crash hua toh poora Task restart hoga.

**Multi-Container Setup**: Ek single task ke andar multiple containers ek saath chal sakte hain jo aapas mein tightly coupled hote hain. Example ke liye, ek main web application container aur uske saath ek sidecar container (jaise log collector ya proxy) ek hi task mein chal sakte hain aur localhost par aapas mein communicate kar sakte hain.

**Task Lifecycle**: Jab ek task start hota hai, toh woh alag-alag states se guzarta hai. Sabse pehle ```PROVISIONING``` (resources allocate hona), phir ```PENDING``` (image download hona), phir ```RUNNING``` (container active hona), aur jab kaam khatam ho jaye ya stop kiya jaye toh ```STOPPED```.

