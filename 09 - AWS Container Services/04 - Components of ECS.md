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


<br>
<br>

### ECS Service (Availability aur Scaling Manager)

Agar aap ek Task ko manually run karte hain aur kisi wajah se woh container crash ho jaata hai ya server band ho jaata hai, toh woh Task dobara apne aap start nahi hoga. Is problem ko solve karne ke liye ECS Service ka use hota hai.

Amazon ECS mein Service ek aisa manager ya controller hota hai jo aapke cluster mein ek specific number (desired count) ke identical tasks ko lagatar chalaye rakhne ke liye zimmedar hota hai.

- **Desired Count Maintain Karna**: ECS Service aapko yeh batane ki suvidha deti hai ki aapko ek hi samay par apni Task Definition ke kitne Tasks running state mein chahiye (ise Desired Count kehte hain, jaise 3 tasks). Agar koi ek task crash hota hai, toh ECS Service turant use detect karti hai aur ek naya task launch karke count ko wapas 3 kar deti hai.

- **Load Balancer Integration**: Jab aapke ek hi application ke 3 ya 4 tasks chal rahe hote hain, toh user ka traffic un sabhi mein barabar batna chahiye. To aap ECS service ko Application Load Balancer (ALB) ya Network Load Balancer (NLB) se jodte hain. ECS Service aapke tasks ko automatically Application Load Balancer (ALB) ya Network Load Balancer (NLB) ke target group se register aur deregister karti hai.

- **Rolling Updates (Zero-Downtime Deployment)**: Jab aap apne application ka naya version (Task Definition v2) deploy karte hain, toh ECS Service pehle naye tasks start karti hai, unki health check karti hai, aur jab woh healthy ho jaate hain, tabhi purane tasks ko band karti hai. Isse users ko koi downtime nahi dikhta.

- **Service Auto Scaling**: Aap service par auto-scaling policies laga sakte hain. Jaise hi CPU utilization 70% se upar jaaye, service apne aap tasks ka count 3 se badha kar 6 kar degi, aur load kam hone par wapas 3 kar degi.

Example: Aap checkout-service banate hain aur usme Desired Count = 3 set karte hain. Agar Mumbai ke ek data center (Availability Zone A) mein network issue aata hai aur wahan chal raha Task down ho jata hai, toh ECS Service turant Availability Zone B mein ek naya Task launch karke checkout system ko bina ruke chalu rakhti hai.

<br>
<br>

### ECS Container Agent (Control Plane aur Server ka Link)

Jab aap EC2 launch type ka use karte hain, toh AWS ECS ke Control Plane (jo backend mein orchestration karta hai) ko aapke EC2 servers se baat karne ki zaroorat hoti hai. Yeh kaam ECS Container Agent karta hai.
- **Software Daemon**: Yeh ek lightweight software (Go language mein likha hua) hai jo har us EC2 instance ke andar install hota hai jo ECS cluster ka hissa hota hai. AWS ke ECS-optimized AMIs mein yeh pehle se install aata hai.
- **Commands Execute Karna**: Jab ECS Control Plane decision leta hai ki kisi EC2 server par ek naya container start karna hai, toh woh Container Agent ko command bhejta hai. Agent us command ko padhkar local Docker daemon ko bolta hai ki ECR se image pull kare aur container start kare.
- **Status Reporting**: Yeh agent lagatar EC2 instance ki health, available CPU/RAM, aur us par chal rahe containers ke status ki jaankari wapas ECS Control Plane ko bhejta rehta hai. (Fargate mein yeh agent AWS ke backend infrastructure mein chhupa hota hai, aapko dikhta nahi hai).


<br>
<br>

## How does all components works?

AWS ECS (Amazon Elastic Container Service) ka End-to-End Working Flow ek real-world e-commerce ya web application ke example se samajhna sabse aasaan hai. Jab ek developer apna code likhta hai aur jab end-user us website ko apne browser mein kholta hai, uske beech backend mein ECS ke saare components ek chain ki tarah milkar kaam karte hain.

<br>

### Phase 1: Code Build aur Image Storage (Deployment se Pehle)

Yeh phase tab shuru hota hai jab developer apna application code taiyaar kar leta hai aur use cloud par bhejne ke liye package karta hai.

- **Docker Image Creation**: Sabse pehle developer apne application code (jaise Node.js, Python, ya Java backend), uski saari libraries, aur system dependencies ko ek Dockerfile ki madad se build karta hai. Is process se ek read-only package banta hai jise Docker Image kehte hain.
- **Amazon ECR mein Authentication**: Ab is image ko AWS cloud par rakhne ke liye developer (ya CI/CD pipeline jaise GitHub Actions ya AWS CodeBuild) AWS CLI ke zariye ek temporary authentication token generate karta hai aur apne local Docker client ko Amazon ECR (Elastic Container Registry) mein login karwata hai.
- **Image Push aur Tagging**: Login hone ke baad, image ko ek unique tag (jaise my-app:v1.0) diya jaata hai aur docker push command chalaya jaata hai. Image layers ke roop mein internet ke zariye Amazon ECR ki repository mein upload ho jaati hai.
- **Security Scanning**: Jaise hi image ECR mein pahunchti hai, ECR ka built-in scanner image ke andar maujood OS packages aur libraries ko check karta hai taaki agar koi purani security vulnerability ho toh pehle hi warning mil jaye.

<br>

### Phase 2: Infrastructure aur Blueprint Setup (Configuration)

Image ECR mein store hone ke baad, ab AWS ECS ko batana padta hai ki is image ko kahan aur kaise chalana hai.

- **ECS Cluster Creation**: Sabse pehle AWS console ya Terraform/CloudFormation ke zariye ek ECS Cluster (jaise production-cluster) banaya jaata hai. Yeh ek logical boundary hai jo aapke compute resources ko organize karegi.
- **Capacity Provider Attachment**: Cluster banane ke baad usme Capacity Provider joda jaata hai. Agar aap serverless chahte hain, toh FARGATE aur FARGATE_SPOT attach karte hain. Agar aap khud ke servers manage karna chahte hain, toh ek EC2 Auto Scaling Group (ASG) banakar use Capacity Provider se link karte hain, jisme ECS-optimized EC2 instances launch hote hain.
- **Task Definition (JSON file) Likha Jaana**: Ab ek Task Definition (JSON format mein) register ki jaati hai. Isme yeh saari details bhari jaati hain:
  - Image URI: Amazon ECR mein rakhi image ka exact link (amazonaws.com).
  - Compute Limits: Task ko kitna CPU (jaise 1024 CPU units = 1 vCPU) aur kitni Memory (jaise 2048 MB = 2 GB RAM) chahiye.
  - Port Mapping: Container ka internal port (jaise port 8080) define kiya jaata hai jahan application request sunega.
  - IAM Roles: Isme Task Execution Role attach hota hai taaki ECS backend ECR se image pull kar sake, aur Task Role attach hota hai taaki andar chal raha code S3 ya DynamoDB ko access kar sake.
  - Logging Configuration: awslogs driver set kiya jaata hai taaki container ka har console output seedha Amazon CloudWatch Logs mein save ho.
 
<br>

### Phase 3: ECS Service aur Load Balancer ka Integration

Ab Task Definition aur Cluster dono taiyaar hain, lekin humein ek aisa manager chahiye jo tasks ko hamesha zinda rakhe aur user traffic ko un tak pahunchaye.

- **Load Balancer aur Target Group Setup**: Sabse pehle ek Application Load Balancer (ALB) banaya jaata hai jo internet se aane wale HTTP/HTTPS traffic ko handle karega. Is ALB ke peeche ek Target Group banaya jaata hai (jiska target type IP hota hai agar aap awsvpc network mode use kar rahe hain).
- **ECS Service Creation**: Ab Cluster ke andar ek ECS Service (jaise ```backend-api-service```) create ki jaati hai. Is service mein aap batate hain:
  - Kaun si Task Definition (```my-app:v1```) chalani hai.
  - Desired Count kitna rakhna hai (maan lijiye ```3``` tasks).
  - Kaun se VPC aur Private Subnets mein tasks ko launch karna hai.
  - Upar banaya gaya ALB Target Group is service ke saath link kar diya jaata hai.
 
<br>

### Phase 4: Orchestration aur Container Launch

Jaise hi aap ECS Service create karne ka button dabate hain, AWS ECS Control Plane ka asli kaam shuru hota hai.

- **Scheduler ka Action**: ECS Service Scheduler dekhta hai ki Desired Count 3 hai, lekin abhi 0 tasks chal rahe hain. Woh turant Capacity Provider ko bolta hai ki 3 tasks chalane ke liye jagah (CPU/RAM) arrange kare.
- **Compute Provisioning**:
  - Agar Fargate hai, toh AWS apne backend pool se 3 isolated micro-VMs allocate karta hai.
  - Agar EC2 hai, toh ECS Scheduler dekhta hai ki cluster ke kin EC2 instances par jagah khali hai (Placement Strategy ke hisaab se, jaise alag-alag Availability Zones mein spread karna). Agar jagah kam padti hai, toh Capacity Provider EC2 Auto Scaling Group ko bolkar naye EC2 servers boot karwata hai.
- **ECS Container Agent ka Kaam**: ECS Control Plane un target servers par chal rahe ECS Container Agent ko API call bhejta hai ki Task Definition ```my-app:v1``` ko start kare.
- **Image Pull aur Container Start**:
  - Task sabse pehle ```PROVISIONING``` state mein jaata hai jahan usko ek Elastic Network Interface (ENI) aur ek private IP address milta hai.
  - Phir Task ```PENDING``` state mein aata hai. Container Agent Task Execution Role ka use karke Amazon ECR se Docker image ko download (pull) karta hai.
  - Image download hote hi Agent local Docker daemon ko command deta hai aur container start ho jaata hai. Ab Task ka status ```RUNNING``` ho jaata hai.

<br>

### Phase 5: Health Checks, Traffic Routing aur Live Operation

Containers start hone ke baad, unhe live users ke traffic ke liye taiyaar kiya jaata hai.

- **ALB Registration**: ECS Service un teeno running tasks ke private IP addresses aur port (8080) ko automatically Application Load Balancer ke Target Group mein register kar deti hai.
- **Health Checks**: ALB har task ke health check endpoint (jaise ```/health```) par HTTP request bhejta hai. Jab container 200 OK response deta hai, toh ALB us task ko Healthy mark kar deta hai.
- **Live User Traffic**: Jab koi user apne browser mein website kholta hai, toh request pehle DNS (Route 53) se hokar Application Load Balancer par jaati hai. ALB round-robin algorithm ka use karke request ko un teeno healthy ECS tasks mein barabar baant deta hai.
- **Logs aur Monitoring**: Container ke andar jo bhi transactions ho rahe hain, unke logs lagatar CloudWatch mein bheje jaate hain. Saath hi Container Agent har task ka CPU aur Memory usage CloudWatch Metrics ko report karta rehta hai.

<br>

### Phase 6: Self-Healing, Auto Scaling aur Rolling Updates

Application live hone ke baad bhi ECS ka kaam khatam nahi hota; yeh lagatar system ko monitor aur maintain karta hai.

- **Self-Healing (Crash Recovery)**: Maan lijiye kisi bug ki wajah se 3 mein se 1 task crash hokar STOPPED ho jaata hai. ALB turant use unhealthy mark karke us par traffic bhejna band kar deta hai. Doosri taraf, ECS Service Scheduler dekhta hai ki running count 2 reh gaya hai jabki Desired Count 3 hai. Woh bina kisi human intervention ke ek naya task launch karta hai, aur kuch hi seconds mein count wapas 3 ho jaata hai.
- **Auto Scaling (Traffic Spike)**: Agar sale ke dauran website par traffic achanak badh jaata hai aur teeno tasks ka average CPU usage 75% cross kar jaata hai, toh CloudWatch Alarm trigger hota hai. Yeh Alarm ECS Application Auto Scaling ko bolta hai, jo Service ka Desired Count 3 se badhakar 6 kar deta hai, aur 3 naye tasks launch ho jaate hain.
- **Zero-Downtime Rolling Update**: Jab developer code mein naya feature daalkar my-app:v2 image ECR mein push karta hai aur Task Definition ka naya revision (v2) banakar Service update karta hai, toh ECS pehle naye v2 tasks launch karta hai. Jab naye tasks ALB health check pass kar lete hain, tabhi purane v1 tasks ko Target Group se drain karke stop kiya jaata hai. Isse users ko ek second ka bhi downtime mehsoos nahi hota.

