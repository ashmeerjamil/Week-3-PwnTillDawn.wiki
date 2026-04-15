STEP 1: RECONNAISSANCE


<img width="710" height="392" alt="image" src="https://github.com/user-attachments/assets/d5c7e24a-9910-4f27-96db-fee9164edb94" />

The command “nmap -sn 10.150.150.0/24” was used to perform a “-sn” "Ping Scan" across the network range.



<img width="778" height="306" alt="image" src="https://github.com/user-attachments/assets/fb42e8a7-ce8e-464c-b03d-166ad76079dc" />


<img width="776" height="241" alt="image" src="https://github.com/user-attachments/assets/559c754b-8e2c-4597-8446-666ec4a23b94" />



STEP 2: SCANNING


<img width="775" height="673" alt="image" src="https://github.com/user-attachments/assets/98e56974-171b-4349-ac17-b528682aa0d2" />

As the image show the http port is open, use gobuster to the port to find any hidden directory.



<img width="776" height="312" alt="image" src="https://github.com/user-attachments/assets/721337d5-7abb-465f-a695-8e9072e75b09" />

The scan reveals the exposed /upload directory. This allows an attacker to upload a malicious payload to a web application and accomplish remote code execution.



<img width="775" height="297" alt="image" src="https://github.com/user-attachments/assets/fc8456b9-81c4-4b5d-9398-8930f9d04063" />


<img width="777" height="315" alt="image" src="https://github.com/user-attachments/assets/096b9574-37f9-487d-ad82-a374e334135f" />



STEP 3: GAINING ACCESS


<img width="257" height="146" alt="image" src="https://github.com/user-attachments/assets/e259d133-92e2-477c-82f2-43d20ff97049" />

The graphic indicates that it can establish a user with administrative privileges. As a result, it is risky since anybody may become an administrator for the web application, which has the greatest level of privilege in the program.



<img width="786" height="275" alt="image" src="https://github.com/user-attachments/assets/e88ce71f-f2fe-4027-a3e5-ee86677a0a4f" />



<img width="792" height="332" alt="image" src="https://github.com/user-attachments/assets/157428e7-97b0-4db2-a588-257e56fcb585" />

We add a test user


<img width="817" height="246" alt="image" src="https://github.com/user-attachments/assets/97abf9a0-f5b4-4393-a1b2-28685029d6d5" />



<img width="773" height="90" alt="image" src="https://github.com/user-attachments/assets/3f09f9e3-9e2a-4e8a-be2d-445bf7d013ee" />


We try upload a file and its successful

<img width="1177" height="375" alt="image" src="https://github.com/user-attachments/assets/589b70db-fdc5-4cde-b218-7a8ce64019cd" />

Use the upload vulnerability to upload a suspicious PHP file into the web application. In this situation, utilize command injection using a web shell.




<img width="771" height="106" alt="image" src="https://github.com/user-attachments/assets/217dbb0d-ba5c-4ef4-bc16-aae0753b868a" />



STEP 4: MAINTAINING ACCESS



<img width="777" height="86" alt="image" src="https://github.com/user-attachments/assets/4ffe724d-bcda-4e55-9aec-42d91fbb4842" />



STEP 5 : PRIVILEGE ESCALATION

Obtain the greatest privilege and locate the flag.

<img width="773" height="226" alt="image" src="https://github.com/user-attachments/assets/c828dec6-cbd4-4637-a9bc-15169d8470f0" />

?cmd=dir C:\Users


<img width="770" height="291" alt="image" src="https://github.com/user-attachments/assets/8e50d646-5874-425f-920c-993cd32c475d" />

?cmd=dir C:\Users\Administrator\


<img width="776" height="113" alt="image" src="https://github.com/user-attachments/assets/416ece66-f134-4c86-9245-0d6d5c961556" />





<img width="775" height="100" alt="image" src="https://github.com/user-attachments/assets/42feb23e-22d7-4cfe-8466-29f96e5aa345" />

?cmd=dir C:\Users\Administrator\Desktop


http://10.150.150.11/upload/11/cmd.php?cmd=type C:\Users\Administrator\Desktop\FLAG1.txt

<img width="773" height="493" alt="image" src="https://github.com/user-attachments/assets/00c71610-612f-451d-81ae-5467405617dc" />





