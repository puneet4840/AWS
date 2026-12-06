# ECS Architecture

AWS ECS (Amazon Elastic Container Service) ka architecture do main layers mein bata hota hai: Control Plane (jo poora decision aur management karta hai) aur Data Plane (jahan aapke actual containers run hote hain).

Matlab jaise kubernetes ke architecture mein 2 planes hote hain, Control plane: Jo data plane ko manage karne ke liye hota hai. Data Plane: Jahan actual container run hote hain. Vaise hi AWS ki ECS service mein 2 planes hote hain Control Plane aur Data Plane.

AWS ECS mein Control Plane jo data plane ko manage karta hai aur data plane jo actual workload yani container ko run karta hai.

Yahan plane ka matlab hai virtual machine yani ek system.

<br>

ECS architecture mein do important parts hote hain: Control Plane aur Data Plane.

Dono ka kaam alag-alag hota hai, lekin dono ek doosre ke saath communicate karke tumhari containerized application ko AWS par run karte hain.
- Control Plane: Application ko manage aur control karta hai. Ye decide aur coordinate karta hai ki kitne containers run hone chahiye, kaunsi configuration use hogi aur Tasks ko kaise launch karna hai.
- Data Plane: Actual compute environment hai jahan tumhare containers run hote hain, application execute hoti hai aur users ki requests process hoti hain.

<br>
<br>

### AWS ECS Architecture (Behind the Scenes Kaise Kaam Karta Hai?)

Jab aap ECS par koi application deploy karte hain, toh AWS ka internal architecture do main layers par kaam karta hai:

### 1. Control Plane (The Brain - AWS Managed):

Control Plane ko ek tarike se samjho ko ek virtual machine hai jisme kuch services run ho rahi hain jo container ko run karne ke liye responsible hain.

Control Plane ECS ka central component hai jise AWS khud manage karta hai. Aapko iske servers dikhayi nahi dete, lekin jab bhi aap koi API call karte hain (jaise naya container start karna ya scale karna), toh request Control Plane ke paas jati hai. Fir Control Plane Data Plane ko instruction deta hai container ko run karne ke liye.

Yeh decide karta hai ki kaun sa container kab chalu hoga, kis server par chalega, aur agar koi container band ho jaaye toh kya karna hai. Yeh poora hissa AWS khud manage karta hai aur iske liye koi extra paisa nahi leta.

Yeh multi-AZ (Availability Zone) architecture par chalta hai taaki single point of failure na ho. Agar ek data center mein koi kharabi aa bhi jaaye, toh bhi Control Plane bina ruke kaam karta rehta hai.

<br>

Control Plane ke ander 4 main components work karte hain:

**A. API Gateway / Frontend**:

Jab aap AWS Console, CLI, ya kisi code ke zariye ECS ko koi command dete hain (jaise "ek naya container start karo"), toh request sabse pehle control plane ke API Gateway par aati hai. Yeh check karta hai ki aapke paas is kaam ko karne ki permission (IAM) hai ya nahi, aur aapki request ka format sahi hai ya nahi.
- **Authentication aur Authorization**: Yeh check karta hai ki request bhejne wala user ya system valid hai ya nahi, aur kya uske paas AWS IAM (Identity and Access Management) ke tahat yeh kaam karne ki permission hai.
- **Validation**: Yeh aapki bheji gayi settings (jaise CPU ya RAM ki demand) ko check karta hai ki kahin aapne koi galat value toh nahi daali hai. Sab kuch sahi hone par yeh request ko aage bhej deta hai.

<br>

**B. Cluster State Store (Central Database)**:

ECS ke paas apna ek internal database hota hai. Is database mein cluster ki har choti-badi jaankari real-time mein save rehti hai, Ye data ko key-value form mein store karta hai:
- Kitne servers (instances) cluster mein jude hue hain.
- Har server par kitni CPU aur RAM khali hai.
- Abhi kitne containers chal rahe hain aur unka IP address kya hai.
- Task ki configuration.
- Container ki confiuration.

<br>

**C. Scheduler (Task Placement Engine)**:

Jab bhi koi naya container chalana hota hai, toh Scheduler is central database se khali resources ka data padhta hai. Phir woh decide karta hai ki naye container ko kis server par rakhna sabse behtar hoga. Yeh decision aapki di gayi settings (jaise CPU bachana hai ya containers ko alag-alag servers par failana hai) ke hisab se liya jaata hai.

<br>

**D. Service Manager (Auto-Recovery System)**:

Aap ECS ko batate hain ki aapki application ke kitne copies (Tasks) hamesha chalne chahiye (ise Desired Count kehte hain). Service Manager lagatar check karta rehta hai ki actual mein kitne tasks chal rahe hain. Agar kisi karan se ek task band ho jaata hai ya server kharab ho jaata hai, toh Service Manager turant Scheduler ko bolta hai ki ek naya task kisi dusre server par chalu kiya jaaye.

<br>
<br>

### 2. Data Plane (Jahan Containers Asal Mein Chalte Hain):

Data Plane ek virtual machine hai jahan apke container actual mein run hote hain.

Yeh woh jagah hai jahan aapke Docker containers actually execute hote hain. Humko pta hai ki containers ko run karne ke liye kisi vm par docker install hona chaiye tabhi docker containers run ho sakte hain. To data plane ke liye AWS apko 2 compute architectures deta hai.

Isliye AWS apko containers run karne ke liye 2 options deta hai:
- Amazon EC2 Launch Type.
- AWS Fargate.

Aap ECS par apne container in dono mein run kar sakte hain.

<br>

**1 - Amazon EC2 launch type (Aapke Manage Kiye Hue Virtual Servers)**:

Is architecture mein humare containers self-managed EC2 instance par chalte hain. Iska matlab hai ki humare paas ek EC2 instance hota hai uspar hum containers run karte hain. EC2 ka saara control humare haath mein hota hai. Is model mein AWS aapko sirf underlying physical hardware deta hai, lekin OS se lekar container runtime tak sab kuch aapki zimmedari hoti hai.

Is model mein aap apne AWS account ke andar khud virtual servers (EC2 instances) banate hain aur unhe apne ECS Cluster se jodte hain. Aapke containers inhi EC2 instances ke upar run hote hain. Jab aap AWS ka official ECS-optimized operating system (AMI) use karte hain, toh har server ke andar teen zaroori programs pehle se install hote hain:
- Container Runtime (Docker Engine): Yeh server ka mukhya software hai jo aapke application code ki image ko ek alag-thalag box (container) ke roop mein chalata hai. Yeh ensure karta hai ki ek container doosre container ki RAM ya files mein dakhal na de.
- 2. Amazon ECS Container Agent: Yeh ek chota sa background software hai jo AWS ne banaya hai. Yeh har EC2 server par chalta hai aur internet/private network ke zariye seedha ECS Control Plane se lagatar juda rehta hai.
  - Control Plane isi Agent ko order bhejta hai ki "falaani image download karo aur container chalu karo".
	- Yeh Agent har kuch second mein server ki CPU/RAM usage aur containers ki health report wapas Control Plane ke database mein bhejta rehta hai.
 
- ECS-Init (Monitoring Service): Yeh ek system-level guard hai. Jaise hi EC2 server boot (chalu) hota hai, ecs-init sabse pehle ECS Container Agent ko start karta hai. Agar kabhi kisi bug ki wajah se ECS Agent crash ho jaaye, toh ecs-init use turant dobara chalu kar deta hai taaki server ka Control Plane se sampark na toote.

**Yeh Kaise Kaam Karta Hai?**:
- Container Instance: Sabse pehle aap ek EC2 instance launch karte hain jisme ECS Agent aur Docker runtime pehle se install hota hai (iske liye AWS ki ECS-Optimized AMI use hoti hai).
- Cluster Registration: Jab yeh EC2 instance boot hota hai, toh iska ECS agent AWS ke Control Plane se baat karta hai aur khud ko aapke ECS Cluster mein register kar leta hai.
- Task Placement: Jab aap koi Task (container) run karne ka command dete hain, toh ECS Control Plane dekhta hai ki aapke EC2 instances mein kitni CPU aur RAM khali hai, aur us hisab se container ko kisi ek EC2 par place kar deta hai.

**EC2 Launch Type model mein Aapki Zimmedariyan (Operational Overhead)**:
- OS aur Security Patching: EC2 instance ke Operating System (Linux/Windows) ko update karna aur security patches lagana aapka kaam hai.
- ECS Agent & Docker Updates: Instance par chal rahe ECS agent aur Docker engine ko time-to-time upgrade karna padta hai.
- Cluster Capacity Scaling: Agar aapke containers ko zyada RAM ya CPU chahiye aur EC2 full ho gaya hai, toh naye EC2 instances add karne ke liye aapko Auto Scaling Groups (ASG) aur Capacity Providers configure karne padte hain.
- Bin-Packing Optimization: Aapko dhyan rakhna padta hai ki EC2 instance par jagah waste na ho (jaise 8GB RAM ke instance par 5GB use ho raha hai aur 3GB bekar pada hai, jiske paise aapko dene hi padenge).

<br>

**2 - AWS Fargate (Serverless Compute Architecture)**:

Fargate mein aapko koi EC2 server banane, uska operating system update karne, ya uski CPU/RAM manage karne ki bilkul zaroorat nahi hoti. Aap bas ECS ko batate hain ki aapke container ko kitni CPU (jaise 1 vCPU) aur kitni RAM (jaise 2 GB) chahiye, aur baaki sab AWS apne internal servers par sambhalta hai.

Ye ek serverless model par kaam karta hai jisme apko server manage karne ki jarurat nahi hoti. Aap bas server ki configuration AWS ko batate ho AWS khud in servers ko manage karta hai aur containers run karta hai.

- **Firecracker MicroVMs (Security Isolation)**: Jab Fargate par aapka ek Task (container) chalta hai, toh AWS apne backend hardware par aapke liye ek bohot hi choti, lightweight, aur poori tarah se alag virtual machine banata hai, jise MicroVM kehte hain. Aapka container is MicroVM ke andar chalta hai. Iska sabse bada fayda yeh hai ki aapke container ka hardware aur kernel kisi doosre customer ke container ke sath share nahi hota. Yeh aapko top-level security deta hai.
- **No Agent Management**: Fargate mein aapko ECS Container Agent install ya update karne ki chinta nahi karni padti. Fargate ka underlying system direct ECS Control Plane ke sath baat karta hai aur container ko launch ya terminate karta hai.

**Yeh Kaise Kaam Karta Hai?**:
- No Servers to Manage: Aapko na koi AMI chunni hai, na hi koi EC2 instance launch karna hai. Aapke AWS account ke EC2 dashboard mein koi instance dikhai nahi dega.
- Task Definition Driven: Aap apni Task Definition mein bas yeh define karte hain ki aapke container ko kitna vCPU (jaise 0.5 vCPU) aur kitni Memory (jaise 1 GB RAM) chahiye.
- MicroVM Isolation: Jaise hi aap Task run karte hain, AWS background mein ek dedicated aur isolated micro-virtual machine (Firecracker technology par based) spin up karta hai, usmein aapka container chalata hai, aur kaam khatam hote hi us machine ko destroy kar deta hai.

**AWS Fargate model mein Aapki Zimmedariyan (Zero Infrastructure Overhead)**:
- Sirf Application Par Focus: Aapko sirf apna Docker image banana hai, networking (VPC/Subnets) aur IAM permissions set karni hain, aur CPU/Memory select karni hai.
- Automatic Scaling: Traffic badhne par Fargate instantly naye containers launch kar deta hai bina kisi underlying server capacity ki chinta kiye.
- High Security Isolation: Har Fargate task apne alag isolated kernel par chalta hai, yani ek task doosre task ke saath OS kernel share nahi karta (EC2 mein ek hi server par chal rahe saare containers ek hi OS kernel share karte hain).

