# AWS ECS Fundmentals

AWS ECS (Elastic Container Service) ek fully managed container orchestration service hai. Yeh aapko server par Docker containers ko aasan tareeqe se chalane (run), rokne (stop), aur manage karne ki suvidha deta hai.

AWS ECS (Amazon Elastic Container Service) ek fully managed container orchestration service hai jo aapko Docker containers ko cloud par easily deploy, manage, aur scale karne ki facility deti hai. Isse aapko apne servers par container runtime ya management software manually install aur maintain karne ki zaroorat nahi padti.

<br>

**Container aur Orchestration ki Zaroorat Kyu Hai?**

Jab aap koi application (jaise Node.js API ya Python backend) banate hain, toh aap uske code, libraries, aur dependencies ko ek Docker Image mein pack karte hain. Jab yeh image run hoti hai, toh usse Container kehte hain.

- Problem: Agar aapke paas sirf 1 ya 2 containers hain, toh aap unhe ek EC2 server par docker run command se chala sakte hain. Lekin production mein jab traffic badhta hai, toh aapko 50 ya 100 containers chalane padte hain.
- Challenges: Agar koi container crash ho jaye toh usse restart kaun karega? Naya code aane par bina downtime ke purane containers ko replace kaun karega? Load balancer ke saath in containers ko connect kaun karega?
- Solution (AWS ECS): ECS in saare management tasks ko automate karta hai.

Matlab production level par containers ko manage karne ke liye ECS ka use hota hai.
