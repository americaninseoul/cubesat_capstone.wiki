## Overview

In recent years, there has been a surge in cyberattacks targeting CubeSats, with hackers attempting to compromise the data intended for transmission from satellites to ground stations. A few months ago, a team successfully breached a satellite's security at Def Con. Just last year, Russian hackers disrupted the Ukrainian satellite Internet service provider Viasat during its ground invasion. On November 18, the pro-Russian hacktivist group Killnet executed a distributed denial-of-service (DDoS) attack against SpaceX's Starlink system, which was providing crucial connectivity to isolated regions in Ukraine.

To address this growing threat, in March 2022, the FBI and CISA recommended that satellite communications providers adopt fundamental security measures, including encryption, monitoring, and patching. Two months later, Space Delta 6 of the US Space Force responded by adding four new squadrons to enhance military defense capabilities and modernize aging satellite control infrastructure. In collaboration, the National Institute of Standards and Technology (NIST), MITRE, and Aerospace Corp., a nonprofit government contractor, developed frameworks for modeling threats and devising countermeasures against space-based cyber threats.

![Cubesat-Image](https://github.com/americaninseoul/cubesat_capstone/blob/main/images/Cubesat.jpg)

Security measurements for the Cubesat


1. Encryption:
   - Encrypt data during transmission to prevent unauthorized interception.
   - Implement encryption for stored data to protect it from unauthorized access.

2. Authentication and Access Control:
   - Use strong authentication mechanisms to control access to CubeSat systems.
   - Implement role-based access control to ensure that only authorized personnel can access specific functionalities.

3. Network Security:
   - Secure communication links by using secure protocols and technologies.
   - Employ firewalls and intrusion detection/prevention systems to monitor and protect against unauthorized network access.

4. Update and Patch Management:
   - Regularly update and patch software to address known vulnerabilities.
   - Ensure that the CubeSat's operating system and applications are kept up-to-date.

5. Physical Security:
   - Implement physical security measures to prevent unauthorized physical access to the CubeSat.
   - Use tamper-evident hardware and enclosures to detect and deter physical tampering.

6. Code Review and Secure Coding Practices:
   - Conduct regular code reviews to identify and address security vulnerabilities.
   - Follow secure coding practices to minimize the risk of introducing security flaws during development.

7. Secure Boot and Firmware Verification:
   - Implement secure boot processes to ensure that only authenticated and unmodified firmware is executed.
   - Verify the integrity of firmware and software to detect any tampering.

8. Monitoring and Logging:
   - Implement comprehensive logging mechanisms to capture and analyze system events.
   - Regularly review logs to detect and respond to security incidents in a timely manner.

9. Payload Isolation:
   - Ensure that payloads are isolated from critical systems to prevent interference with essential CubeSat functions.
   - Implement proper sandboxing or virtualization techniques for added security.

10. Resilience and Redundancy:
    - Design CubeSat systems with redundancy to mitigate the impact of failures or attacks.
    - Implement failover mechanisms to maintain critical functions in case of a compromise.

11. Incident Response Plan:
    - Develop and regularly test an incident response plan to efficiently respond to security incidents.
    - Define procedures for isolating compromised systems, conducting forensic analysis, and implementing corrective actions.
