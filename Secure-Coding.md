## # **# Overview**

This page provides training on security principles and concepts related to coding. Coding with a security first attitude will reduce risk in the long run.

## Threat Modeling
The best way to prepare for or prevent a security incident is to understand all points of attack and to assess the risk of each one. This goes back to the Security Mindset detailed in our other security training materials. Points of entry include ports on a computer, any intercept-able network traffic, memory leaks in a computer, etc.

## Secrets
When developing an application, you will use secrets (API tokens, database credentials, session keys, etc.) somewhere as variables in your program. These must be handled correctly such that they are not uploaded to the internet (GitHub), able to be manipulated by an unauthorized party, or exposed in another way.

[Secret Management](https://www.imperva.com/learn/data-security/secret-management/#:~:text=Secret%20management%20is%20a%20practice,can%20be%20simple%20to%20achieve).

## Dependencies
Context
Using external libraries or other dependencies in your code is a common practice. Some of these libraries and their versions have known vulnerabilities that are actively exploited on a wide scale.

## Methods
Tools like the resource below can help detect insecure dependencies in your project. Using tools like below and researching before using certain dependencies will limit your overall risk.

[Dependency Check](https://jeremylong.github.io/DependencyCheck/)

## General Guidelines - CIA Triad
The CIA triad, as we’ve covered before, is a great tool for visualizing the security of a given system. Applying this to development can help us grasp the fundamentals of secure coding:

## Confidentiality
This means that all data is only accessible by those it is intended to be accessible to. This includes commands sent to the satellite, logs, secrets, etc. This is accomplished by proper authorization and access control.

## Integrity
Integrity is ensuring the stability of data at rest, in processing and in transit. In development this applies mostly to logging errors and implementing handlers to ensure the program is terminated when undesirable operations are occurring. The unintended manipulation of variables or input can crash or corrupt programs, or even worse, open a vulnerability to attackers.

## Availability
Availability means that all services, data and systems will remain accessible as expected. This includes satellite communications, the satellite computer, the PICS ground station computer, etc. Availability can be attacked by overloading a system with requests, cutting an essential network connection, pulling the plug on the power to a system, etc.

 