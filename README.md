# Lab 9 Bind and Reverse Shells

Objective

This project focused on understanding attacker post-exploitation behavior by creating and interacting with bind and reverse shells. The objective was to simulate how attackers gain remote command execution, bypass firewalls, and maintain control over compmromised systems. By exploring shell behavior, the lab strengthened my understanding of detection indicators and threat analysis from both offensive and defensive perspectives.

Skills Learned

- Understanding differences between bind and reverse shells
- Creating shell sessions using netcat, socat, and scripting techniques
- Recognizing shell-related network patterns and post-exploitation activity
- Learning shell stabilization, privilege escalation context, and connection flow
- Analyzing how shell-based attacks appear in logs and network telemetry

Tools Used

- netcat (nc) for basic bind/reverse shell creation
- socat for interactive shell sessions and PTY upgrades
- bash & Python techniques for shell generation
- Linux networking tools (ss, netstat) to observe shell connections

Steps

1. Verified the availability and install paths of Netcat, Ncat, and Socat to confirm all required networking tools were present for reverse shell creation and encrypted communication

   <img width="468" height="435" alt="image" src="https://github.com/user-attachments/assets/85ed0cda-ca13-43ef-97e5-2f475dc680b3" />

3. Outlined the offensive, defensive, and detection implications of shell access, including abnormal network connections, suspicious process spawning, persistence risks, and SOC-level detection indicators

   <img width="463" height="633" alt="image" src="https://github.com/user-attachments/assets/a3901ed2-3418-4faf-9602-ac4941d9417d" />

5. Executed a Bash TCP reverse shell payload that redirected standard input and output over the network to the attacker listener

   <img width="468" height="117" alt="image" src="https://github.com/user-attachments/assets/2725a2df-a1c7-4254-b53b-94c63a1bdea7" />

7. Launched a Netcat listener on port 8888 to receive an incoming reverse shell session for interactive command execution

   <img width="468" height="249" alt="image" src="https://github.com/user-attachments/assets/8c56101a-12e0-450e-b6ac-f5ab65eedab1" />

9. Performed post-exploitation file and directory enumeration on the compromised Metasploitable host to identify accessible data and persistence locations

   <img width="468" height="210" alt="image" src="https://github.com/user-attachments/assets/4cec5bfd-e8c6-472b-aeea-3acae447bae8" />

11. Established a TLS-encrypted reverse shell connection using Socat to simulate covert, encrypted command-and-control traffic

    <img width="468" height="84" alt="image" src="https://github.com/user-attachments/assets/c8c2dd52-bb86-4061-bc2a-7918e90bad0d" />

13. Enumerated active listening ports using netstat to detect unauthorized services and potential command-and-control backdoors

    <img width="468" height="215" alt="image" src="https://github.com/user-attachments/assets/e9900f5d-096a-4990-8a36-c4c5c9c56d3e" />

15. Created a custom shell activity monitoring script (monitor_shells.sh) to automate detection of Netcat, Bash, and Socat-based reverse shells

    <img width="468" height="233" alt="image" src="https://github.com/user-attachments/assets/dfa80ca4-9930-444c-a1be-24de56c68b46" />

17. Implemented firewall mitigation using iptables to block inbound reverse shell traffic on port 4444, demonstrating defensive containment

    <img width="468" height="280" alt="image" src="https://github.com/user-attachments/assets/8c26cb6a-36f9-4661-b238-478d23601817" />

19. Exploited a vulnerable web ping endpoint using crafted POST data to inject and execute system commands remotely

    <img width="468" height="313" alt="image" src="https://github.com/user-attachments/assets/b40c31c7-dd8c-477d-a656-ea46ce1afc2e" />

21. Prepared a persistence demonstration script by applying executable permissions, simulating how attackers maintain long-term access

    <img width="468" height="171" alt="image" src="https://github.com/user-attachments/assets/2c49e09b-9c75-4e39-87b7-8d7412967fc8" />

    

    
