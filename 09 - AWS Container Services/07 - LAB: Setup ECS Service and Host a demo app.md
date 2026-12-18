# LAB: Setup ECS Service and Host a demo app

Is hands-on lab mein hum bilkul scratch se shuru karenge: ek simple web application banayenge, uski Docker image taiyaar karke Amazon ECR mein upload karenge, aur phir AWS ECS (Fargate) par ek Application Load Balancer (ALB) ke saath use live host karenge.

**Prerequisites (Lab Shuru Karne Se Pehle)**:

Aapke computer par yeh 3 cheezein install aur configured honi chahiye:
- AWS Account: Ek active AWS account jisme aapko IAM, ECR, ECS, aur VPC access ho.
- AWS CLI: Terminal mein aws configure chala kar apni Access Key, Secret Key, aur Region (jaise ap-south-1 Mumbai) set kar lein.
- Docker Desktop: Aapke laptop par Docker running state mein hona chahiye.

<br>
<br>

### Phase 1: Scratch Se Application aur Dockerfile Banana

Sabse pehle hum apne local computer par ek simple Node.js web application banayenge jo browser mein ek message dikhayega aur ek /health route dega (jo Load Balancer ke health check ke kaam aayega).

- **Project Folder Banayein**: Apne terminal/command prompt mein ek naya folder banayein aur uske andar jayein:
```
mkdir ecs-hands-on-lab
cd ecs-hands-on-lab
```

- **Application Code Likhein** (```app.js```): Is folder mein app.js naam ki file banayein aur neeche diya gaya code paste karein:
```
const http = require('http');
const os = require('os');

const PORT = 8080;

const server = http.createServer((req, res) => {
  if (req.url === '/health') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('OK');
    return;
  }

  res.writeHead(200, { 'Content-Type': 'text/html' });
  res.end(`
    <html>
      <body style="font-family: Arial; text-align: center; margin-top: 50px;">
        <h1>🚀 Congratulations! Aapka App AWS ECS Fargate par Live Hai!</h1>
        <p><strong>Container Hostname:</strong> ${os.hostname()}</p>
      </body>
    </html>
  `);
});

server.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

Note: Yahan os.hostname() har container ka unique ID dikhayega, jisse baad mein aapko pata chalega ki Load Balancer alag-alag containers par traffic bhej raha hai.

- **Dockerfile Banayein**: Isi folder mein bina kisi extension ke Dockerfile naam ki file banayein aur yeh instructions likhein:
```
# Lightweight Node.js base image use karein
FROM node:18-alpine

# Container ke andar working directory set karein
WORKDIR /app

# Apni app.js file ko container mein copy karein
COPY app.js .

# Container ka port 8080 expose karein
EXPOSE 8080

# Container start hone par yeh command chalayein
CMD ["node", "app.js"]
```

- **Local Test (Optional par Recommended)**: Check karein ki image sahi build ho rahi hai ya nahi:
```
docker build -t my-ecs-app .
```

<br>
<br>

### Phase 2: Amazon ECR Mein Docker Image Upload Karna

Ab humein apni local Docker image ko AWS cloud par Amazon ECR (Elastic Container Registry) mein bhejna hai taaki ECS wahan se ise download kar sake.

**1. ECR Repository Banayein**:
- AWS Management Console mein login karein aur search bar mein ECR (Elastic Container Registry) kholein.
- Create repository button par click karein.
- Visibility settings ko Private rehne dein.
- Repository name mein ```my-ecs-web-app``` likhein aur neeche Create repository par click karein.

**2. Image Push Commands Chalayein**:
- Ab apni nayi bani repository ```my-ecs-web-app``` par click karein aur upar right side mein View push commands button dabayein.
- Wahan aapko 4 commands dikhengi. Apne terminal mein ek-ek karke unhe chalayein (neeche example diya gaya hai, aap console se apne account ID wali commands copy karein):

Step A (ECR Login):
```
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <AAPKA_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com
```

Step B (Image Tagging):
```
docker tag my-ecs-app:latest <AAPKA_ACCOUNT_ID>about:sanitized
```

Step C (Image Push):
```
docker push <AAPKA_ACCOUNT_ID>about:sanitized
```

Upload poora hone ke baad ECR console ko refresh karein. Aapko v1 tag ke saath image dikhegi. Uska Image URI copy karke kahin note kar lein.

<br>
<br>

### Phase 3: Security Groups Taiyaar Karna (Firewall Rules)

Network traffic ko control karne ke liye humein do Security Groups banane honge: pehla Load Balancer ke liye (jo internet se traffic lega) aur doosra ECS Tasks ke liye (jo sirf Load Balancer se traffic lega).

1. VPC Console Kholein: AWS Console mein VPC search karein aur left menu mein Security Groups par click karein.
2. ALB Security Group Banayein:
   - Create security group par click karein.
   - Name: ```ecs-alb-sg```, Description: ```Allow HTTP from internet```, VPC: Apna default VPC select karein.
   - Inbound rules mein Add rule dabayein: Type = HTTP, Port = 80, Source = Anywhere-IPv4 (0.0.0.0/0).
   - Create par click karein.
3. ECS Task Security Group Banayein
   - Dobara Create security group par click karein.
   - Name: ```ecs-tasks-sg```, Description: ```Allow traffic only from ALB```, VPC: Same default VPC.
   - Inbound rules mein Add rule dabayein: Type = Custom TCP, Port range = 8080, Source = Custom mein upar banaya gaya ecs-alb-sg select karein.
   - Create par click karein.
  
<br>
<br>

### Phase 4: ECS Cluster Banana

Ab hum apne containers ko chalane ke liye ek logical boundary (Cluster) banayenge.

- AWS Console mein ECS (Elastic Container Service) kholein.
- Left sidebar mein Clusters par click karein aur Create cluster dabayein.
- Cluster name mein ```my-fargate-cluster``` likhein.
- Infrastructure section mein AWS Fargate (serverless) pehle se selected hoga (ise aise hi rehne dein taaki humein koi EC2 server manage na karna pade).
- Neeche Create button par click karein. Kuch seconds mein cluster active ho jayega.

<br>
<br>

### Phase 5: Task Definition (Blueprint) Register Karna

Ab hum ECS ko batayenge ki kaun si image chalani hai, kitna CPU/RAM chahiye, aur kaun sa port use hoga.

1. ECS left sidebar mein Task definitions par click karein aur Create new task definition dabayein.
2. Task definition family mein ```my-web-app-task``` naam dein.
3. Infrastructure requirements:
   - Launch type: AWS Fargate.
   - Operating system/Architecture: Linux/X86_64 (Agar aap Mac M1/M2/M3 par image build kar rahe hain, toh ya toh docker build --platform linux/amd64 use karein ya yahan Linux/ARM64 chunein).
   - Task size: CPU = 0.5 vCPU, Memory = 1 GB.
   - Task execution role: ecsTaskExecutionRole select karein (agar nahi hai toh dropdown mein "Create new role" chunein).
4. Container - 1 Details:
   - Name: ```web-container```.
   - Image URI: Phase 2 mein copy kiya gaya ECR Image URI (...:v1) paste karein.
   - Port mappings: Container port = 8080, Protocol = TCP, App protocol = HTTP
5. Baaki settings default chhod kar neeche Create button par click karein.

<br>
<br>

### Phase 6: ECS Service aur Application Load Balancer (ALB) Launch Karna

Yeh aakhri aur sabse important step hai jahan hum Service banayenge jo ek saath 2 containers (Tasks) chalayegi aur unhe Load Balancer se jodegi.

1. Apne cluster ```my-fargate-cluster``` ke andar jayein, Services tab par click karein, aur Create dabayein.

2. Environment:
   - Compute options: Launch type -> FARGATE.

3. Deployment configuration:
   - Application type: Service.
   - Family: ```my-web-app-task``` (jo abhi banaya) aur Revision: 1 (LATEST).
   - Service name: ```my-web-service```.
   - Desired tasks: 2 (Taaki high availability ke liye ek saath 2 containers chalein).

4. Networking:
   - VPC: Default VPC select karein aur kam se kam 2-3 Subnets select rehne dein.
   - Security group: Use an existing security group chunein aur Phase 3 mein banaya gaya ecs-tasks-sg select karein (default SG ko hata dein).
   - Public IP: Turned ON rakhein (taaki default VPC mein Fargate internet ke zariye ECR se image pull kar sake).

5. Load balancing (Optional section ko expand karein):
   - Load balancer type: Application Load Balancer chunein.
   - Create a new load balancer select karein aur naam ```my-ecs-alb``` dein.
   - Listener: Port 80, Protocol HTTP.
   - Target group: Create new target group chunein, naam ```my-ecs-tg``` dein.
   - Health check path: /health likhein (yaad rakhein humne Phase 1 ke code mein /health route banaya tha!).

6. Neeche Create button par click karein.

<br>
<br>

### Verification: Apni Live Website Check Karna

- Service create hone mein lagbhag 2 se 3 minute lagenge. Service ke Tasks tab mein jaakar dekhein ki dono tasks ka status RUNNING ho gaya hai ya nahi.
- Jab dono tasks RUNNING ho jayein, toh AWS Console mein EC2 service kholein aur left menu mein niche Load Balancers par click karein.
- Apne my-ecs-alb load balancer ko select karein aur uska DNS name (jaise https://amazonaws.com) copy karein.
- Is DNS name ko apne web browser mein http:// ke saath open karein.
- Aapko screen par aapki live website dikhegi! Page ko baar-baar refresh karne par aap dekhenge ki Container Hostname badal raha hai, jiska matlab hai Load Balancer aapke dono ECS containers ke beech traffic distribute kar raha hai.



DONE!!!
