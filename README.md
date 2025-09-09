<h1>Security Control Implementation</h1>

<h2> 📌 Description</h2>
This project demonstrates the implementation and testing of Remote Desktop Protocol (RDP) and Secure Shell (SSH) controls in a simulated enterprise environment. The goal was to strengthen remote access security for an organization (FICBANK) by applying industry best practices and validating their effectiveness.
<br />


<h2>🛠️ Tools & Technologies</h2>

- <b>Windows Virtual Machine</b> 
- <b>Kali Linux Virtual Machine</b>
- <b>Remote Desktop Protocol (RDP)</b>
- <b>Secure Shell (SSH)</b>
- <b>Wireshark (traffic monitoring & analysis)</b>


<h2>🔒 Key Security Controls</h2>

<b>RDP Best Practices<b>
- <b>Enabled Network Level Authentication (NLA)<b>
- <b>Configured multi-factor authentication<b>
- <b>Applied firewall rules to restrict access by IP and port<b>
- <b>Enforced complex password requirements<b>
- <b>Kept systems updated to patch vulnerabilities<b>

<b>SSH Best Practices<b>
- <b>Configured strong, unique password policies<b>
- <b>Restricted SSH port access with firewall rules<b>
- <b>Logged and monitored all SSH connections<b>
- <b>Used Wireshark to analyze suspicious network activity<b>

<h2>🚀 Implementation & Testing</h2>
- <b>Created user accounts and assigned them to the Remote Desktop Users group</b> 
- <b>Verified secure login via RDP with MFA and NLA enabled</b> 
- <b>Connected from a Kali VM to a Windows VM using SSH commands and validated secure remote access</b> 
- <b>Repeated process in reverse (Windows PowerShell to Kali)Windows Virtual Machine</b> 
- <b>Captured and analyzed network traffic during testing with Wireshark</b> 

<h2>✅ Outcome</h2>
- <b>Successfully implemented secure remote access for both RDP and SSH</b> 
- <b>Demonstrated working controls that mitigate risks of unauthorized access/b>
- <b>Provided a scalable framework for organizations to strengthen remote access resilience</b>

<h2>📸 Walkthrough:</h2>

<p align="center">
Create a user account and password: <br/>
<img src="https://i.imgur.com/62TgaWL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Select the disk:  <br/>
<img src="https://i.imgur.com/tcTyMUE.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Enter the number of passes: <br/>
<img src="https://i.imgur.com/nCIbXbg.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Confirm your selection:  <br/>
<img src="https://i.imgur.com/cdFHBiU.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Wait for process to complete (may take some time):  <br/>
<img src="https://i.imgur.com/JL945Ga.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sanitization complete:  <br/>
<img src="https://i.imgur.com/K71yaM2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Observe the wiped disk:  <br/>
<img src="https://i.imgur.com/AeZkvFQ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
