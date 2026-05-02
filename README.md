🔐 Vulnerability Assessment using Nessus

📌 Project Overview

This project demonstrates a vulnerability assessment performed using Nessus Essentials to identify potential security weaknesses in a system. The scan focuses on detecting open ports, running services, and known vulnerabilities.

---

🎯 Objectives

- Perform vulnerability scanning on a target system
- Identify open ports and active services
- Analyze vulnerability severity levels
- Provide recommendations to improve security

---

🛠️ Tools Used

- Nessus Essentials
- Web Browser (Nessus Dashboard)

---

⚙️ Methodology

1. Installed and configured Nessus Essentials
2. Created a Basic Network Scan
3. Targeted local system ("192.168.1.11")
4. Executed the scan
5. Analyzed detected vulnerabilities
6. Generated a detailed report

---

📊 Scan Summary

Severity| Count
Critical| 0
High| 0
Medium| 0
Low| 0
Info| 24

📌 Observation:
All findings were informational, indicating no immediate critical threats.

---

🔍 Key Findings

1. SMB Service Detection

- Ports: 139/tcp, 445/tcp
- Indicates file-sharing service is active
- Useful for network communication but may expose system if misconfigured

2. Service Detection

- Identifies active services running on open ports
- Helps understand system exposure

3. Open Ports

- Multiple ports detected as open
- Can increase attack surface if not secured

---

⚠️ Risk Analysis

Although no high-risk vulnerabilities were found, informational findings reveal system configurations that attackers could use for reconnaissance.

---

✅ Recommendations

- Disable unnecessary services
- Close unused ports
- Configure firewall rules
- Keep system updated with patches
- Perform regular vulnerability scans

---

📁 Project Structure

📦 Vulnerability-Assessment
 ┣ 📄 Vulnerability_Report.pdf
 ┣ 📁 Screenshots
 ┗ 📄 README.md

---

📸 Screenshots

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/16cf397d-f12e-4f43-8082-229e51f1c610" />

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/12a03066-f1c1-4942-bc04-3b881c130331" />



---

🎓 Learning Outcomes

- Hands-on experience with vulnerability scanning
- Understanding of CVE and risk levels
- Report generation and analysis skills

---

🔗 References

- Nessus Documentation
- Cybersecurity Best Practices
- CVE Database

---

👨‍💻 Author

Nandhitha V N 
2nd year 
B.sc forensic science

---

⭐ If you found this project useful, consider giving it a star!
