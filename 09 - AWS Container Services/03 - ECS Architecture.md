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
