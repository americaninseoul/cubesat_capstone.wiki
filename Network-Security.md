# Overview
This page provides training on security principles and concepts regarding communication between two computers. Methods to protect networks are constantly changing, so this will provide some basic information to get you started.

Networks are collections of devices and applications. When linked together, these assets serve core business functions. Network managers can place devices on different network segments, while they may also be geographically distant. But they are all part of the same community of workstations, servers, switches, and gateways.\
\
![Overview](https://github.com/americaninseoul/cubesat_capstone/blob/main/images/overview_image.png)

# Main Types
There are several ingredients of networking security policies. Common approaches include:

**Access control** – access control tools check all entry requests. Access management gateways ensure only users with the correct credentials can access network assets. Security policies define access levels. These policies describe the privileges of each user. They apply automatically when users try to access the system. Firewall protections also prevent illicit access.

**Application security** – app security ensures the proper configuration of applications running on the network. The code of apps can be vulnerable to external attacks. For example, attackers exploit vulnerabilities in app code to access network resources. Application security tests all apps and applies patches to update code.

**Data loss prevention** - proactively seeks to protect sensitive data. Data loss prevention tools log the location of critical data. They apply segmentation to guard that data against cybercriminals.

**Malware protection** – anti-malware tools scan all incoming traffic for malicious code. Scanning can include network threats like spyware and ransomware. Both variants can extract data and lead to significant costs.

**Web gateways** – Secure Web Gateways filter traffic entering and leaving the network. They use tools like DNS filtering to block unsafe websites and allow access to core web-based resources.

**Email security** – specialist email security tools scan emails sent from work accounts. This includes emails passing through on-premises workstations as well as remote devices. Email clients also feature tools to filter spam messages from phishers.

**Behavior monitoring** – security tools can monitor user behavior within the network perimeter. AI-assisted tools scan for abnormal traffic and access requests. Or they may check for access requests from unusual geographical locations.

**Virtual private networks** – VPNs apply encryption to network traffic. Encryption guards data passing between remote workstations and network servers.

# Network Security Controls
Levels of control make securing networks easier to understand. There are three control levels. Companies should factor them all into their security strategies:

**Physical** – physical security measures deal with the physical status of devices. Office devices may demand several credentials before permitting access. Companies must physically secure servers and other data storage devices via locks and access controls. Security setups may include cameras and biometric scanners to add extra assurance.

**Technical** – these controls protect data flows across the computer network. They also guard data resting on network devices. Technical controls cover locally-connected servers and workstations. But they also include remote working devices and SaaS services used by employees. They seek to prevent external attacks without harming network performance.

**Administrative** – these controls deal with user behavior. Administrative controls include Identity and Access Management systems that check all access requests. Security policies set out privileges for each user. Systems onboard new hires and delete obsolete accounts to prevent credential theft. Staff training is also a major administrative challenge.

# CIA Triad Model
The CIA model is the most popular way of visualizing security methods for modern networks. This model is the basis for defense-in-depth, which means defending connected assets across all network layers. "CIA" refers to the initials of the model's core principles. These ideas include:

**Confidentiality** – all sensitive information and user data must be protected and remain confidential. External attackers should not have access to network resources of any kind.

**Integrity** – network managers retain complete control over application configurations. Only authorized admins can make code changes or set security policies. Network teams have total awareness of device connections and visibility of network traffic.

**Availability** – resources should be available to authorized users at all times. Employees should be able to access workloads and transfer data from remote workstations. But security tools must minimize the freedom of unauthorized users.

Network managers must enforce all three CIA principles across the entire network. In practice this means using several of the networking security approaches mentioned above. For example, traffic monitoring identifies which users are accessing specific apps at a given moment. But it also means employing the right tools to achieve the CIA triad model.

# Network security tools
### Firewalls
Firewalls are the foundation of most security setups. They create **a barrier between internal traffic flows and the external internet**. And they can also operate internally to create zones of trust. In this case, firewalls enforce segmentation strategies. They limit east-west traffic inside the perimeter, minimizing freedom of movement for attackers.

### IPS (Intrusion Prevention Systems)
Intrusion Prevention Systems **allow managers to take a pre-emptive security approach**. IPS tools check network traffic flows for malicious agents and suspicious activity. They quarantine and record threats that emerge and remove threats when detected. IPS tools generally use packet inspection, including protocol analysis. Signature Matching also helps to prevent exploit kit attacks.

### Load balancers
A load balancer **uses algorithms to determine traffic flows across the network**. Traffic balancing helps to avoid bottlenecks but also has cybersecurity benefits. For example, load balancers can divert traffic when a service attack (or DDoS) occurs.

### Sandboxes
A sandbox operates alongside IPS tools to **actively block aggressive malware**. Sandboxes create emulated environments. These environments assess network traffic and can identify attack techniques like port scanning that other scanners often miss.

### NTA/NDR
Network Traffic Analysis tools **use AI to analyze network traffic**. They compare real-time traffic to secure baselines. Baseline comparison allows traffic analysis tools to detect anomalies and report attacks before they cause harm.

# Encryption
Encryption is the method by which information is converted into a code that hides the information's true meaning. The science of encrypting and decrypting information is called cryptography.

In computing, unencrypted data is also known as plaintext, and encrypted data is called ciphertext. The formulas used to encode and decode messages are called encryption algorithms, or ciphers.

To be effective, a cipher includes a variable as part of the algorithm. The variable, which is called a key, is what makes a cipher's output unique. When an encrypted message is intercepted by an unauthorized entity, the intruder has to guess which cipher the sender used to encrypt the message, as well as what keys were used as variables. The time and difficulty of guessing this information is what makes encryption such a valuable security tool.

Encryption has been a longstanding way for sensitive information to be protected.  Historically, it was used by militaries and governments.  In modern times, encryption is used to protect data stored on computers and storage devices, as well as data in transit over networks.  

Encryption plays an important role in securing many different types of information technology assets. It provides the following:

**Confidentiality** encodes the message's content.

**Authentication** verifies the origin of a message.

**Integrity** proves the contents of a message have not been changed since it was sent.

**Nonrepudiation** prevents senders from denying they sent the encrypted message.\
\
![Encryption Operation](https://github.com/americaninseoul/cubesat_capstone/blob/main/images/encryption_operation.png)

### What are the benefits of encryption?
The primary purpose of encryption is to protect the confidentiality of digital data stored on computer systems or transmitted over the internet or any other computer network.

In addition to security, the adoption of encryption is often driven by the need to meet compliance regulations. A number of organizations and standards bodies either recommend or require sensitive data to be encrypted in order to prevent unauthorized third parties or threat actors from accessing the data. For example, the Payment Card Industry Data Security Standard (PCI DSS) requires merchants to encrypt customers' payment card data when it is both stored at rest and transmitted across public networks.

### What are the disadvantages of encryption?
While encryption is designed to keep unauthorized entities from being able to understand the data they have acquired, in some situations, encryption can keep the data's owner from being able to access the data as well.

Key management is one of the biggest challenges of building an enterprise encryption strategy because the keys to decrypt the cipher text have to be living somewhere in the environment, and attackers often have a pretty good idea of where to look.

There are plenty of best practices for encryption key management. It's just that key management adds extra layers of complexity to the backup and restoration process. If a major disaster should strike, the process of retrieving the keys and adding them to a new backup server could increase the time that it takes to get started with the recovery operation.

Having a key management system in place isn't enough. Administrators must come up with a comprehensive plan for protecting the key management system. Typically, this means backing it up separately from everything else and storing those backups in a way that makes it easy to retrieve the keys in the event of a large-scale disaster.