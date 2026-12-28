# EKS (Elastic Kubernetes Service) Overview 

Amazon EKS (Elastic Kubernetes Service) ek fully managed Kubernetes service hai jisko Amazon Web Services (AWS) ne banaya hai. Simple aur seedhe shabdon mein kahein, toh yeh aapko AWS cloud par bina khud ke Kubernetes Control Plane (Master Nodes) ko install, setup, aur maintain kiye Kubernetes clusters chalane ki suvidha deti hai.

Amazon Elastic Kubernetes Service (EKS) AWS ki ek fully managed Kubernetes service hai jo bina khud ka Kubernetes control plane install, operate, ya maintain kiye AWS cloud aur on-premises par Kubernetes applications run karne ki suvidha deti hai.

Aaj ke modern software development mein microservices aur containers ka use bohot badh gaya hai. Jab aapke paas 5-10 containers hote hain, toh unhe manage karna aasaan hota hai, lekin jab production environment mein hundreds ya thousands containers chal rahe hote hain, toh unhe handle karne ke liye ek container orchestration tool ki zaroorat padti hai. Kubernetes duniya ka sabse popular open-source container orchestration platform hai, aur AWS EKS usi Kubernetes ko AWS par chalane ka sabse reliable aur enterprise-ready tareeka hai.

Jis tarah AWS ECS Amazon ka apna container orchestration system hai, usi tarah AWS EKS open-source Kubernetes (K8s) par chalta hai—jo poori duniya mein container orchestration ka sabse popular aur standard tool hai.

- Amazon EKS runs vanilla Kubernetes which is upstream certified conformant version of Kubernetes.
- Amazon EKS supports 4 versions of Kubernetes.

<br>
<br>

### Amazon EKS Ki Zaroorat Kyun Padi? (Problem & Solution)

Agar aap AWS par Kubernetes chalana chahte hain, toh aapke paas do options hote hain:
- **Self-Managed Kubernetes (EC2 par khud setup karna)**: Isme aap khud EC2 instances launch karte hain, unpar Kubernetes ke Master Nodes aur Worker Nodes install karte hain, etcd database configure karte hain, certificates manage karte hain, aur security patches lagate hain. Agar Master Node crash ho gaya toh poora cluster down ho sakta hai. Yeh kaam bohot complex aur time-consuming hota hai.
- **AWS EKS (Managed Service)**: AWS ne is complexity ko khatam karne ke liye EKS banaya. Isme Kubernetes ka Control Plane (Master Nodes) poori tarah AWS manage karta hai. Aapko sirf apni applications aur Worker Nodes par focus karna hota hai.

<br>

Kubernetes ek bohot hi powerful open-source system hai, lekin agar aap ise khud apne servers (EC2 instances) par manually install karke chalayein, toh aapko kai badi pareshaniyon ka samna karna padta hai:

- **Control Plane Management Ki Mushkil**: Kubernetes ke dimaag (Control Plane) ko chalane ke liye aapko kam se kam 3 Master Nodes setup karne padte hain, unpar etcd database configure karna padta hai, SSL certificates generate karne padte hain, Scheduler, aur Controller Manager setup karne padte hain aur unhe 24/7 monitor karna padta hai.
- **High Availability (HA) Ki Chinta**: Agar aapka ek Master Node crash ho gaya, toh poora cluster ruk sakta hai. Ise multi-AZ (alag-alag data centers) mein sync rakhna bohot complex hota hai.
- **Upgrades aur Security Patches**: Kubernetes ke naye versions har kuch mahine mein aate hain. Bina downtime ke poore cluster ko upgrade karna aur security patches lagana ek full-time team ka kaam hai.

**EKS Ne Kya Solve Kiya?**

Amazon EKS ne is poore Control Plane ki zimmedari apne upar le li. EKS is poore Control Plane ko khud manage karta hai. AWS aapke liye Control Plane ko automatically 3 alag-alag Availability Zones mein run karta hai, unhealthy master nodes ko apne aap replace karta hai, automated backups leta hai, aur aapko sirf ek single click mein Kubernetes version upgrade karne deta hai. Aapko sirf apne Worker Nodes (jahan aapki application ke containers chalte hain) par dhyan dena hota hai.

<br>
<br>

### Kubernetes ke Core Concepts (EKS Context Mein)

EKS ko acche se samajhne ke liye iske andar chalne wale basic building blocks ko samajhna zaroori hai:

- **Cluster**: Control Plane aur Data plane ye dono EC2 instance hote hain, In dono ke combination ko cluster kaha jata hai. Ye ek logical boundary hoti hain jo instances ko seperate karke rakhti hai. Ek company apne dev, staging, aur production environments ke liye alag-alag EKS clusters bana sakti hai.

- **Node**: Ek physical ya virtual machine (EC2 instance) jo cluster ka hissa hoti hai aur jis par applications run hoti hain.

- **Pod**: Kubernetes mein aap direct container nahi chalate, balki container ko ek wrapper ke andar rakhte hain jise Pod kehte hain. Ek Pod ke andar ek ya ek se zyada containers (jaise Docker containers) ho sakte hain jo ek hi network namespace aur storage share karte hain.

- **Deployment**: Aap ek YAML file likhte hain jise Deployment kehte hain. Ismein aap batate hain ki order-service ke 4 Pods hamesha chalne chahiye aur kaun si Docker image (jo Amazon ECR mein rakhi hai) use karni hai. Agar aap image ka version v1 se v2 karte hain, toh Deployment bina kisi downtime ke ek-ek karke purane Pods ko naye Pods se replace (Rolling Update) kar deta hai.
  
- **Service**: Pods temporary hote hain—jab bhi koi Pod restart hota hai, uska IP address badal jata hai. Service ek permanent IP address aur DNS name provide karti hai taaki users ya doosre microservices bina IP address ki chinta kiye Pods se connect kar sakein. Pods bante aur bigadte rehte hain, isliye unke IP addresses badalte rehte hain. Kubernetes Service un sabhi Pods ke upar ek fixed IP address aur DNS name banati hai.
  - Internal communication ke liye ClusterIP service use hoti hai (jaise order-service ko payment-service se baat karni ho).
  - Bahar ke internet users ka traffic laane ke liye LoadBalancer service use hoti hai, jo AWS mein automatically ek Network Load Balancer (NLB) ya Application Load Balancer (ALB) create kar deti hai.

<br>
<br>

### Amazon EKS Architecture (Control Plane vs Data Plane)

EKS ka architecture do mukhya hisson mein bata hota hai: EKS Control Plane (jise AWS manage karta hai) aur EKS Data Plane (jahan aapke actual application containers run hote hain).

**EKS Control Plane (AWS Managed EC2)**:

Control Plane Kubernetes cluster ka dimaag (brain) hota hai. Yeh decide karta hai ki kaunsa container kahan chalega, agar koi container crash ho jaye toh use restart kaise karna hai, aur scaling kab karni hai. Control Plane actual mein ek EC2 instance hota jisme kubernetes cluster ke multiple services chal rahi hoti hain, ye sab services milkar data plane ko manage karti hain jahan apke actual containers run hote hain.

Jab aap ek EKS cluster banate hain, toh AWS apne khud ke internal VPC mein aapke liye ek dedicated aur isolated Kubernetes Control Plane provision karta hai. Yeh kisi bhi doosre customer ke saath share nahi hota. Control plane ke EC2 instance ko aap dekh nahi sakte, ye internally AWS ke data center mein chalta hai.

High Availability (Multi-AZ): AWS Control Plane ke components ko kam se kam 3 alag-alag Availability Zones (data centers) mein chalata hai. Agar ek data center down bhi ho jaye, tab bhi aapka Kubernetes cluster bina kisi rukawat ke chalta rehta hai.

<br>

Control Plane ke ander kon konsi services chalti hain:

- **kube-apiserver (API Server)**: Yeh Kubernetes ka front door hai. Jab aap ```kubectl``` command chalate hain (jaise ```kubectl get pods```), toh request seedha isi API server par aati hai. Yeh request ko authenticate karta hai, validate karta hai, aur cluster ke state ko update karta hai. AWS traffic ke hisaab se is API server ko automatically scale karta hai.
- **etcd (Cluster Database)**: Yeh ek distributed key-value database hai jisme cluster ka poora state store hota hai—jaise kaunsi service chal rahi hai, kitne containers hain, aur kya configuration hai. AWS iska automated backup aur encryption manage karta hai.
- **kube-scheduler**: Jab koi naya container (Pod) banta hai, toh scheduler check karta hai ki kis server (Node) par CPU aur RAM khali hai, aur us Pod ko wahan place kar deta hai.
- **kube-controller-manager**: Yeh background mein lagatar check karta rehta hai ki cluster ka desired state (jo aapne YAML mein likha hai) aur actual state match kar raha hai ya nahi.

<br>

**EKS Data Plane (Jahan Containers Chalte Hai)**:

Control plane sirf decisions leta hai; aapke application containers Data Plane ke compute nodes par run hote hain. EKS aapko Data Plane par container chalane ke teen main tarike deta hai:

- **EKS Managed Node Groups**: Ismein AWS aapke liye EC2 instances banata hai aur unhe automatically aapke EKS cluster se jod deta hai. In nodes par ```kubelet``` (jo Control Plane se order leta hai) aur ```kube-proxy``` (jo networking handle karta hai) pehle se install hote hain. Jab Kubernetes ka naya version aata hai, toh aap ek click mein in nodes ko OS patching aur node drain/upgrade (rolling update) kar sakte hain.

- **AWS Fargate (Serverless Nodes)**: Isme aapko koi EC2 server manage nahi karna padta. Isme aap batate hain ki apke pod ko kitna CPU aur Memory chaiye. Kubernetes Pod ki requirement ke hisab se har Pod ke liye AWS ek isolated micro-VM spin up karta hai aur Pod ko wahan run kar deta hai, aur aap sirf utne CPU aur RAM ke paise dete hain jitna Pod use karta hai.

- **Self-Managed Nodes**: Agar aapko EC2 instances par extreme level ka control chahiye (jaise custom Linux kernel settings ya specific security agents), toh aap khud EC2 instances banakar unhe EKS cluster se register kar sakte hain. Aap EC2 instance par manually Kubernetes kubelet aur container runtime install karte hain, aur unhe EKS cluster se register karte hain.


<br>
<br>

### End-to-End Working Flow (EKS par App Kaise Chalta Hai?)

- **Cluster Creation**: DevOps engineer AWS Console, eksctl CLI, ya Terraform se ek EKS Cluster banata hai (AWS Control Plane ready hota hai) aur saath mein ek Managed Node Group (jaise 2 t3.medium EC2 instances) jorta hai.
- **Image Storage**: Developer apni Docker image build karke Amazon ECR mein push karta hai.
- **Manifest Writing**: Engineer ek ```deployment.yaml``` file likhta hai jisme ECR image ka link aur ```replicas: 3``` define karta hai, aur ek ```service.yaml``` / ```ingress.yaml``` file banata hai.
- **Deployment Command**: Laptop se ```kubectl apply -f deployment.yaml``` command chalaya jaata hai. Yeh request EKS Control Plane ke API Server par jaati hai.
- **Scheduling & Execution**: API server is data ko etcd mein save karta hai. Scheduler dekhta hai ki 3 Pods banane hain, aur unhe Worker Nodes par assign karta hai. Worker nodes par chal raha kubelet agent ECR se image pull karke 3 containers start kar deta hai.
- **Traffic Routing**: AWS Load Balancer Controller ek ALB create karta hai aur internet se aane wale users ke traffic ko un teeno Pods par distribute karna shuru kar deta hai.

<br>
<br>

### Amazon EKS Pricing Model

EKS ka billing structure do parts mein samjha ja sakta hai:
- **Control Plane Cost**: Har ek EKS cluster chalane ke liye AWS $0.10 per hour charge karta hai (jo lagbhag $72 se $73 per month per cluster hota hai), chahe aap us cluster mein 1 Pod chalayein ya 1000 Pods. (Jabki ECS mein Control Plane bilkul FREE hota hai).
- **Data Plane Cost**: Aapke Worker Nodes (EC2 instances, EBS volumes) ya AWS Fargate Pods jitna compute use karte hain, uska regular AWS charge alag se lagta hai.

