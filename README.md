# Basic-Cybersecurity-Risk-Assesment - Internship
**SCENARIO**: BrightLayer Stores (simulated, 8 employees) uses: employee email accounts, shared computers, a company website, cloud storage with invoices, user passwords, and a public Wi-Fi router.

## 1. Five Important Assests
1. Employee email accounts – Used for business communication, customer or supplier contact, and password resets. Compromised email could expose sensitive business information.
2. Shared computers – Employees use these systems to access company resources, cloud files, and perform daily work. They may contain credentials, business files, browser sessions, and other sensitive information.
3. Company website – Represents BrightLayer Stores online and may support customer interaction, main channel for sales or business operations. Website compromise could damage the company's reputation and availability.
4. Cloud storage with invoices – Contains important financial and business records, and customer and supplier details. Unauthorized access, deletion, or modification could cause financial and operational damage.
5. User passwords – key to every email, computers, cloud storage, and other systems. Weak or reused passwords could allow attackers to gain access to multiple resources.

## 2. Three Potential Threats
1. Phishing – An attacker could send convincing phishing emails to employees to steal passwords or deliver malware.
2. Insider threat attack – A malicious or negligent employee could misuse their authorized access to steal, leak, modify, or accidentally expose company information, including invoices stored in cloud storage.
3. Unauthorized network attack – An attack could target the public Wi-Fi router to gain unauthorized network access, intercept traffic, or attempt to reach company devices.

## 3. Three Vulnerabilities
1. Weak or reused user passwords without MFA – Employees may use simple passwords or reuse the same password across email, cloud storage, and other services.
2. Excessive access permissions or lack of activity monitoring – Employees may have access to files and systems beyond their job requirements, and suspicious activities may go unnoticed.
3. Public Wi-Fi on the same network as business devices – The router has no separation between guest traffic and the shared computers, so connected visitors can reach internal devices.

## 4. Associated Risks
1. Phishing + weak passwords with no MFA→ Account compromise and data loss (Impact).
An attacker could trick an employee into revealing their login credentials through a phishing email. The attacker might then access the employee email accounts or cloud storage containing invoices or other data. This could lead to data theft, financial loss, and reputational damage. Impact = High.
2. Insider threat + excessive access permissions or lack of activity monitoring → data theft or misuse (Impact).
A malicious or negligent employee could access, copy, modify, or delete invoices and other sensitive information. This could cause financial losses, business disruption, and loss of customer trust. Impact = High.
3. Unauthorized network attacker + Public Wi-Fi on the same network as business devices → unauthorized access to company resources (Impact). 
An attacker could exploit weak router security to access the network or attempt to compromise connected devices. This could lead to credential theft, data exposure, or disruption of business operations. Impact = High.

## 5. 5.Security Recommendations
1. Enable multi-factor authentication (MFA) – Require MFA for employee email and cloud storage will blocks most attacks that rely on a stolen password through phishing.
2. Enforce a strong password policy – Unique, long passwords per account reduce the damage from any single leak.
3. Apply the principle of least privilege – This prevents employees from accessing sensitive files they do not need for their jobs.
4. Monitor user activity and maintain audit logs – This helps detect suspicious activities, such as unauthorized invoice downloads or file deletion.
5. Secure the public Wi-Fi router – Changing default credentials, updating firmware, and enabling WPA2/WPA3 encryption reduces the risk of unauthorized network access.
6. Maintain regular, secure backups – This helps recover important business data if files are accidentally or maliciously deleted.
7. Install endpoint protection (antivirus/EDR) on all computers  –  It detects and blocks malware before it spreads.
