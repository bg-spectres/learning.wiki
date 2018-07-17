# OWASP Top 10 2017

## What is OWASP
[The Open Web Application Security Project](https://www.owasp.org/index.php/Main_Page), or OWASP, is a non-profit initiative dedicated to improving the security of web applications.

OWASP develops standards and provides guidance on development, testing, and tools. OWASP’s mission is to raise the visibility of software security, so that individuals and organizations worldwide can make informed decisions about true software security risks.

## OWASP Top 10
[The OWASP Top 10](https://www.owasp.org/index.php/Category:OWASP_Top_Ten_Project) is a powerful awareness document for web application security. It represents a broad consensus about the most critical security risks to web applications. Project members include a variety of security experts from around the world who have shared their expertise to produce this list.

Securing a web application is an enormous task, and the OWASP Top 10 list helps you prioritize your efforts by addressing those flaws that pose the most immediate security risks.

Adopting the OWASP Top 10 is perhaps the most effective first step towards changing the software development culture within your organization into one that produces secure code.

## What's new in OWASP Top 10 2017
The following table provides a summary of the differences between the [OWASP 2013](https://www.owasp.org/images/f/f8/OWASP_Top_10_-_2013.pdf), [OWASP 2017](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf) (and now rejected [OWASP 2017 RC1](https://www.owasp.org/images/3/3c/OWASP_Top_10_-_2017_Release_Candidate1_English.pdf)) list of Top 10 vulnerabilities:

<<Image>>

Also we can see how OWASP Top 10 2017 RC1 looked like.

<<Image>>

As seen above, there have been some serious changes, so let's see what Top 10 vulnerabilities are all about.

## OWASP Top 10 Application Security Risks 2017
### A1 - Injection
Injection flaws, such as SQL, NoSQL, OS, and LDAP injection, occur when untrusted data is sent to an interpreter as part of a command or query. The attacker’s hostile data can trick the interpreter into executing unintended commands or accessing data without proper authorization. Read more [here](https://www.owasp.org/index.php/Injection_Flaws).
### A2 - Broken Authentication
Application functions related to authentication and session management are often implemented incorrectly, allowing attackers to compromise passwords, keys, or session tokens, or to exploit other implementation flaws to assume other users’ identities (temporarily or permanently). Read more [here](https://www.owasp.org/index.php/Broken_Authentication_and_Session_Management).
### A3 - Sensitive Data Exposure
Many web applications and APIs do not properly protect sensitive data, such as financial, healthcare, and PII. Attackers may steal or modify such weakly protected data to conduct credit card fraud, identity theft, or other crimes. Sensitive data may be compromised without extra protection, such as encryption at rest or in transit, and requires special precautions when exchanged with the browser. Read more [here](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf).