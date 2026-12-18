# Autoscaling in ECS

AWS ECS (Amazon Elastic Container Service) mein Auto Scaling ek aisa automated mechanism hai jo aapke application par aane wale user traffic ya workload ke hisaab se containers (Tasks) aur unhe chalane wale servers (Infrastructure) ki sankhya ko apne aap badhata (Scale Out) aur ghatata (Scale In) hai.

AWS ECS Auto Scaling ek automated mechanism hai jo aapke application par aane wale live traffic aur workload ke hisaab se running containers (Tasks) aur underlying servers (EC2 Instances) ki sankhya ko apne aap badhata (Scale Out) aur ghatata (Scale In) hai

Iska sabse bada fayda yeh hai ki jab website par traffic achanak badh jaaye toh aapka application slow ya crash nahi hota, aur jab raat ke samay traffic kam ho jaaye toh extra containers band ho jaate hain jisse aapka AWS bill bachta hai.

ECS mein Auto Scaling ko samajhne ke liye iske 2 alag-alag layers (Service Auto Scaling aur Cluster Auto Scaling) aur iski 3 main scaling policies ko detail mein samajhna zaroori hai:

<br>
<br>

### ECS Auto Scaling ke Do Mukhya Layers

AWS ECS mein auto scaling do alag levels par kaam karti hai. Aapke containers badhne ke saath-saath unhe chalane ke liye compute power (CPU/RAM) bhi badhni chahiye.

ECS mein scaling sirf containers ki nahi hoti, balki underlying infrastructure ki bhi hoti hai. Isliye yeh do levels par kaam karta hai.


**1. Service Auto Scaling (Container / Task Level Scaling)**:
- Yeh sabse common aur important layer hai. Isme Application Auto Scaling service ka use karke aapki ECS Service ke Desired Task Count ko kam ya zyada kiya jata hai.
- Jaise hi traffic badhta hai, yeh running containers ki sankhya 2 se badhakar 5 ya 10 kar deta hai. Traffic kam hone par wapas 2 par le aata hai.

Kaise Kaam Karta Hai: Maan lijiye aapne minimum 2 Tasks aur maximum 20 Tasks set kiye hain. Jab CPU ya RAM ka load badhta hai, toh ECS Service naye Tasks launch karti hai. Jab load kam hota hai, toh extra Tasks ko terminate kar deti hai.

Fargate vs EC2:
- Agar aap AWS Fargate use kar rahe hain, toh aapko sirf Service Auto Scaling configure karni hoti hai kyunki servers AWS khud backend mein provision karta hai.
- Agar aap EC2 Launch Type use kar rahe hain, toh Service Auto Scaling sirf naye Tasks create karne ki koshish karegi—lekin agar EC2 machines par CPU/RAM khali nahi hoga, toh woh Tasks PENDING state mein atak jayenge. Yahin par doosri layer kaam aati hai.

<br>

**2. Cluster Auto Scaling (Infrastructure / EC2 Node Level Scaling)**:

Yeh layer sirf tab use hoti hai jab aap EC2 Launch Type par containers chala rahe hon. Isme ECS Capacity Providers aur EC2 Auto Scaling Groups (ASG) milkar kaam karte hain.

Kaise Kaam Karta Hai: Maan lijiye Service Auto Scaling ne 10 naye Tasks launch karne ka order diya, lekin aapke cluster ke EC2 servers par sirf 4 Tasks ki hi jagah bachi hai. Baaki ke 6 Tasks PENDING state mein atak jayenge.

Yahan Cluster Auto Scaling (CAS) kaam aata hai. Yeh Capacity Providers ka use karke automatically EC2 Auto Scaling Group (ASG) ko bolta hai ki naye EC2 servers launch kare taaki pending tasks ko jagah mil sake. Jab tasks kam hote hain aur EC2 servers khali baithe rehte hain, toh CAS un extra servers ko terminate kar deta hai. (Note: Agar aap AWS Fargate use kar rahe hain, toh aapko Cluster Auto Scaling setup karne ki zaroorat nahi hoti kyunki Fargate mein serverless compute infinite aur automatic hota hai).

<br>
<br>

### Service Auto Scaling ki 3 Mukhya Policies

Aap apni ECS Service mein yeh decide kar sakte hain ki tasks kab aur kis base par badhne chahiye. Iske 3 tarike hain.

Matlab Aap ECS ko teen alag-alag tariko se bata sakte hain ki kab scale karna hai.

**A. Target Tracking Scaling Policy (Sabse Popular aur Smart)**:

Yeh bilkul ek room ke Air Conditioner (AC) thermostat ki tarah kaam karta hai. Aap AC mein 24°C set kar dete hain; ab room garam hoga toh AC cooling badhayega, aur thanda hoga toh kam kar dega.

Kaise Kaam Karta Hai: Aap ek target metric aur uski value set karte hain (jaise ```ECSServiceAverageCPUUtilization = 70%```). AWS CloudWatch lagatar aapke tasks ka average CPU usage check karta hai aur task count ko is tarah adjust karta hai ki CPU hamesha 70% ke aas-paas bana rahe.

Available Metrics:
- ECSServiceAverageCPUUtilization (Average CPU %).
- ECSServiceAverageMemoryUtilization (Average RAM %).
- ALBRequestCountPerTarget (Load Balancer se har ek container par aane wali requests ki sankhya).

Real-World Example: Maan lijiye aapne ALBRequestCountPerTarget = 1000 set kiya hai (yaani har container ek minute mein max 1000 requests handle kare) aur aapke 2 tasks chal rahe hain (total capacity 2000 requests). Achanak aapke app par 5,000 requests aane lagti hain. Target Tracking turant calculate karega (5000 / 1000 = 5) aur automatically 3 naye tasks launch karke total count 5 kar dega. Jab traffic wapas 2000 par aayega, toh 3 tasks band ho jayenge.

<br>

**B. Step Scaling Policy (Thresholds ke Hisaab se Jump)**:

Target Tracking ke opposite, Step Scaling mein aap khud rules likhte hain ki kis level par kitne exact tasks add ya remove karne hain. Isme CloudWatch Alarms ka use hota hai.

Kaise Kaam Karta Hai: Aap alag-alag steps (thresholds) define karte hain ki agar metric itna badhe toh kitne Tasks add karne hain.
- Agar CPU 60% se 80% ke beech jaaye -> +2 Tasks add karo.
- Agar CPU 80% se upar jaaye -> +5 Tasks ek saath add karo.
- Agar CPU 30% se neeche aaye -> -1 Task remove karo.

Real-World Example: Aap ek Online Ticket Booking App chala rahe hain jahan kisi bade concert ki tickets thik 12:00 PM baje khulne wali hain. 12:00 PM hote hi traffic achanak 10x ho jaata hai aur CPU seedha 85% par pahunch jaata hai. Target Tracking dheere-dheere tasks badhayega, lekin Step Scaling 85% dekhte hi seedha +5 ya +10 tasks ek hi jhatke mein launch kar dega taaki users ko "Server Busy" error na dikhe.

<br>

**C. Scheduled Scaling Policy (Time-Based Prediction)**:

Jab aapko pehle se pata ho ki kis din aur kis samay aapke application par traffic badhne wala hai, toh metrics ka intezar karne ke bajay aap time ke hisaab se scaling schedule kar sakte hain.

Kaise Kaam Karta Hai: Aap cron expressions ya date/time set karte hain ki falana time par Minimum aur Maximum task count kya hona chahiye.

Real-World Example:
- Food Delivery App (Zomato/Swiggy jaisa): Aapko pata hai ki har roz dopahar 12:00 PM se 2:30 PM (Lunch time) aur raat 7:30 PM se 10:30 PM (Dinner time) orders sabse zyada aate hain. Aap Scheduled Scaling laga sakte hain ki subah 11:45 AM par hi automatically minimum tasks 4 se badhakar 20 kar diye jayein (taaki 12 baje traffic aane se pehle containers ready rahein), aur raat 11:00 PM ke baad wapas 4 kar diye jayein.

- Corporate Internal Portal: Subah 9:00 AM par 10 tasks start hon aur shaam 7:00 PM ke baad sirf 1 task chale.

<br>
<br>

### Auto Scaling ke Important Concepts (Jo Production mein Zaroori Hain)

Auto Scaling setup karte waqt kuch technical settings ka dhyan rakhna bohot zaroori hota hai warna aapka system baar-baar tasks start aur stop karta rahega (jise Flapping kehte hain):

**Minimum, Desired, aur Maximum Capacity**:
- **Minimum Capacity**: Yeh woh sabse kam sankhya hai jisse neeche tasks kabhi nahi jayenge (jaise 2, taaki high availability bani rahe).
- **Maximum Capacity**: Yeh upper limit hai (jaise 50), taaki kisi DDoS attack ya code bug ki wajah se infinite containers launch hokar aapka AWS bill lakhon mein na pahunch jaaye.

**Cooldown Period (Scale-Out aur Scale-In Cooldown)**:
- **Scale-Out Cooldown** (e.g., 60 seconds): Jab ek naya task launch hota hai, toh use boot hone aur traffic lene mein 30-40 seconds lagte hain. Cooldown period ECS ko bolta hai ki naya task launch karne ke baad 60 seconds tak ruk kar dekho ki CPU kam hua ya nahi, turant aur tasks mat launch karo.
- **Scale-In Cooldown** (e.g., 300 seconds): Tasks ko band karne (Scale In) ka cooldown hamesha zyada rakha jaata hai (jaise 5 minute). Agar traffic sirf 1 minute ke liye kam hua hai aur phir badh gaya, toh baar-baar containers delete aur recreate karne se bachne ke liye Scale-In slow rakha jaata hai.

**Scale-In Protection**:
- Maan lijiye aapka ek container kisi user ka 10-minute lamba video render kar raha hai ya payment process kar raha hai, aur usi waqt average CPU kam hone ki wajah se Auto Scaling ne Scale-In trigger kar diya. Agar ECS us busy container ko band kar dega toh user ka kaam fail ho jayega.
- Isse bachne ke liye aapka application code ECS ke local endpoint par API call karke khud par Scale-In Protection enable kar sakta hai. Jab tak woh task apna kaam khatam karke protection hatata nahi, Auto Scaling use touch nahi karega.

<br>
<br>

### End-to-End Working Flow (Ek Complete Scenario)

Maan lijiye aapne ek E-commerce website ECS Fargate par host ki hai (Min = 2, Max = 10, Target CPU = 60%):

- **Normal Time**: Website par kam users hain. 2 tasks chal rahe hain aur dono ka CPU 25% hai.
- **Sale Live Hui** (Traffic Spike): Users achanak badhe aur dono tasks ka CPU 85% cross kar gaya.
- **CloudWatch Detection**: CloudWatch metrics dekhta hai ki average CPU 60% ke target se upar hai aur Application Auto Scaling ko alert bhejta hai.
- **Scale Out**: Auto Scaling calculate karta hai ki load sambhalne ke liye 2 aur tasks chahiye. Woh ECS Service ka Desired Count 2 se 4 kar deta hai.
- **Load Distribution**: Naye 2 tasks launch hokar Application Load Balancer se jud jaate hain. Ab traffic 4 containers mein bat jaata hai aur average CPU wapas 45% par aa jaata hai.
- **Sale Khatam (Scale In)**: Raat ko traffic kam hota hai aur chaaron tasks ka CPU gir kar 15% reh jaata hai. 5 minute (Scale-In Cooldown) tak wait karne ke baad, Auto Scaling dheere-dheere 2 extra tasks ko drain karke stop kar deta hai, aur system wapas 2 tasks par aa jaata hai.
