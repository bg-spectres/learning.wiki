## What is OWASP
![OWASP logo](https://www.owasp.org/images/b/b1/Logo3.jpg)

[The Open Web Application Security Project](https://www.owasp.org/index.php/Main_Page), or OWASP, is a non-profit initiative dedicated to improving the security of web applications.

OWASP develops standards and provides guidance on development, testing, and tools. OWASP’s mission is to raise the visibility of software security, so that individuals and organizations worldwide can make informed decisions about true software security risks.

## OWASP Top 10
[The OWASP Top 10](https://www.owasp.org/index.php/Category:OWASP_Top_Ten_Project) is a powerful awareness document for web application security. It represents a broad consensus about the most critical security risks to web applications. Project members include a variety of security experts from around the world who have shared their expertise to produce this list.

Securing a web application is an enormous task, and the OWASP Top 10 list helps you prioritize your efforts by addressing those flaws that pose the most immediate security risks.

Adopting the OWASP Top 10 is perhaps the most effective first step towards changing the software development culture within your organization into one that produces secure code.

## What's new in OWASP Top 10 2017
The following table provides a summary of the differences between the [OWASP 2013](https://www.owasp.org/images/f/f8/OWASP_Top_10_-_2013.pdf), [OWASP 2017](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf) (and now rejected [OWASP 2017 RC1](https://www.owasp.org/images/3/3c/OWASP_Top_10_-_2017_Release_Candidate1_English.pdf)) list of Top 10 vulnerabilities:

[[https://github.com/bg-spectres/learning/blob/master/Images/Level3/OWASP/AboutOWASP/whatsnew.png|alt=what's new in OWASP top 10 2017]]

Also we can see how OWASP Top 10 2017 RC1 looked like.

[[https://github.com/bg-spectres/learning/blob/master/Images/Level3/OWASP/AboutOWASP/whatsnewRC1.jpg|alt=what's new in OWASP top 10 2017 RC1]]

As seen above, there have been some serious changes, so let's see what Top 10 vulnerabilities are all about.

## OWASP Top 10 Application Security Risks 2017
### A1 - Injection
>Injection flaws, such as SQL, NoSQL, OS, and LDAP injection, occur when untrusted data is sent to an interpreter as part of a command or query. The attacker’s hostile data can trick the interpreter into executing unintended commands or accessing data without proper authorization. Read more [here](https://www.owasp.org/index.php/Injection_Flaws).
### A2 - Broken Authentication
>Application functions related to authentication and session management are often implemented incorrectly, allowing attackers to compromise passwords, keys, or session tokens, or to exploit other implementation flaws to assume other users’ identities (temporarily or permanently). Read more [here](https://www.owasp.org/index.php/Broken_Authentication_and_Session_Management).
### A3 - Sensitive Data Exposure
>Many web applications and APIs do not properly protect sensitive data, such as financial, healthcare, and PII. Attackers may steal or modify such weakly protected data to conduct credit card fraud, identity theft, or other crimes. Sensitive data may be compromised without extra protection, such as encryption at rest or in transit, and requires special precautions when exchanged with the browser. Read more [here](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf).
### A4 - XML External Entities (XXE)
>Many older or poorly configured XML processors evaluate external entity references within XML documents. External entities can be used to disclose internal files using the file URI handler, internal file shares, internal port scanning, remote code execution, and denial of service attacks. Read more [here](https://www.owasp.org/index.php/XML_External_Entity_(XXE)_Processing).
### A5 - Broken Access Control
>Restrictions on what authenticated users are allowed to do are often not properly enforced. Attackers can exploit these flaws to access unauthorized functionality and/or data, such as access other users' accounts, view sensitive files, modify other users’ data, change access rights, etc. Read more [here](https://www.owasp.org/index.php/Broken_Access_Control).
### A6 - Security Misconfiguration
>Good security requires having a secure configuration defined and deployed for the application, frameworks, application server, web server, database server, platform, etc. Secure settings should be defined, implemented, and maintained, as defaults are often insecure. Additionally, software should be kept up to date. Read more [here](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf).
### A7 - Cross-Site Scripting (XSS)
>XSS flaws occur whenever an application includes untrusted data in a new web page without proper validation or escaping, or updates an existing web page with user-supplied data using a browser API that can create HTML or JavaScript. XSS allows attackers to execute scripts in the victim’s browser which can hijack user sessions, deface web sites, or redirect the user to malicious sites. Read more [here](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)).
### A8 - Insecure Deserialization
>Insecure deserialization often leads to remote code execution. Even if deserialization flaws do not result in remote code execution, they can be used to perform attacks, including replay attacks, injection attacks, and privilege escalation attacks. Read more [here](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf).
### A9 - Using Components with Known Vulnerabilities
>Components, such as libraries, frameworks, and other software modules, run with the same  privileges as the application. If a vulnerable component is exploited, such an attack can facilitate serious data loss or server takeover. Applications and APIs using components with known vulnerabilities may undermine application defenses and enable various attacks and impacts. Read more [here](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf).
### A10 - Insufficient Logging & Monitoring
>Insufficient logging and monitoring, coupled with missing or ineffective integration with incident response, allows attackers to further attack systems, maintain persistence, pivot to more systems, and tamper, extract, or destroy data. Most breach studies show time to detect a breach is over 200 days, typically detected by external parties rather than internal processes or monitoring. Read more [here](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf).

## Notable Mentions
As noted by OWASP be shouldn't forget about other important application security risks (in alphabetical order):
* Clickjacking (CAPEC-103)
>Clickjacking, also known as a "UI redress attack", is when an attacker uses multiple transparent or opaque layers to trick a user into clicking on a button or link on another page when they were intending to click on the the top level page. Thus, the attacker is "hijacking" clicks meant for their page and routing them to another page, most likely owned by another application, domain, or both. 
Using a similar technique, keystrokes can also be hijacked. With a carefully crafted combination of stylesheets, iframes, and text boxes, a user can be led to believe they are typing in the password to their email or bank account, but are instead typing into an invisible frame controlled by the attacker. Read more [here](https://www.owasp.org/index.php/Clickjacking).
* Cross-Site Request Forgery (CSRF) (CWE-352)
>A CSRF attack forces a logged-on victim’s browser to send a forged HTTP request, including the victim’s session cookie and any other automatically included authentication information, to a vulnerable web application. Such an attack allows the attacker to force a victim’s browser to generate requests the vulnerable application thinks are legitimate requests from the victim. Read more [here](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)).
* Denial of Service (CWE-400) (Was 2004 Top 10 – Entry 2004-A9)
>The Denial of Service (DoS) attack is focused on making a resource (site, application, server) unavailable for the purpose it was designed. There are many ways to make a service unavailable for legitimate users by manipulating network packets, programming, logical, or resources handling vulnerabilities, among others. If a service receives a very large number of requests, it may cease to be available to legitimate users. In the same way, a service may stop if a programming vulnerability is exploited, or the way the service handles resources it uses. 
Sometimes the attacker can inject and execute arbitrary code while performing a DoS attack in order to access critical information or execute commands on the server. Denial-of-service attacks significantly degrade the service quality experienced by legitimate users. These attacks introduce large response delays, excessive losses, and service interruptions, resulting in direct impact on availability. Read more [here](https://www.owasp.org/index.php/Application_Denial_of_Service).
* Deserialization of Untrusted Data (CWE-502)
>Data which is untrusted cannot be trusted to be well formed. Malformed data or unexpected data could be used to abuse application logic, deny service, or execute arbitrary code, when deserialized. Read more [here](https://www.owasp.org/index.php/Deserialization_of_untrusted_data).
* Expression Language Injection (CWE-917)
>Expression Language (EL) Injection happens when attacker controlled data enters an EL interpreter. With EL implementations prior to 2.2, attacker can recover sensitive server side information available through implicit objects. This includes model objects, beans, session scope, application scope, etc. The EL 2.2 spec allows method invocation, which permits an attacker to execute arbitrary code within context of the application. This can manipulate application functionality, expose sensitive data, and branch out into system code access-- posing a risk of server compromise. 
A specific pattern exists in certain version of the Spring Framework, where Spring JSP tags will double resolve EL. In versions prior to 3.0.6, it is not possible to disable this functionality, and the pattern must be avoided. Read more [here](https://www.owasp.org/index.php/Expression_Language_Injection) and [here](http://cdn2.hubspot.net/hubfs/315719/ExpressionLanguageInjection.pdf?t=1474664200268).
* Information Leakage (CWE-209) and Improper Error Handling (CWE-388) (Was part of 2007 Top 10 – Entry 2007-A6)
>Applications can unintentionally leak information about their configuration, internal workings, or violate privacy through a variety of application problems. Applications can also leak internal state via how long they take to process certain operations or via different responses to differing inputs, such as displaying the same error text with different error numbers. Web applications will often leak information about their internal state through detailed or debug error messages. Often, this information can be leveraged to launch or even automate more powerful attacks. Read more [here](https://www.owasp.org/index.php/Top_10_2007-Information_Leakage_and_Improper_Error_Handling) and [here](http://projects.webappsec.org/w/page/13246936/Information%20Leakage).
* Insufficient Attack Protection (CWE-778,-CWE 799, WASC-21)
>The majority of applications and APIs lack the basic ability to detect, prevent, and respond to both manual and automated attacks. Attack protection goes far beyond basic input validation and involves automatically detecting, logging, responding, and even blocking exploit attempts. Application owners also need to be able to deploy patches quickly to protect against attacks. Read more [here](https://www.owasp.org/index.php?title=Top_10_2017-A7-Insufficient_Attack_Protection&redirect=no).
* Hotlinking Third Party Content (CWE-829)
>Read more [here](https://seclab.cs.ucsb.edu/media/uploads/papers/jsinclusions.pdf).
* Malicious File Execution (CWE-434) (Was 2007 Top 10 – Entry 2007-A3)
>Malicious file execution vulnerabilities are found in many applications. Developers will often directly use or concatenate potentially hostile input with file or stream functions, or improperly trust input files. On many platforms, frameworks allow the use of external object references, such as URLs or file system references. When the data is insufficiently checked, this can lead to arbitrary remote and hostile content being included, processed or invoked by the web server. Read more [here](https://www.owasp.org/index.php/Top_10_2007-Malicious_File_Execution).
* Mass Assignment (CWE-915)
>Mass assignment is a computer vulnerability where an active record pattern in a web application is abused to modify data items that the user should not normally be allowed to access such as password, granted permissions, or administrator status. Read more [here](https://en.wikipedia.org/wiki/Mass_assignment_vulnerability).
* Server-Side Request Forgery (SSRF) (CWE-918)
>The web server receives a URL or similar request from an upstream component and retrieves the contents of this URL, but it does not sufficiently ensure that the request is being sent to the expected destination. Read more [here](https://cwe.mitre.org/data/definitions/918.html).
* Underprotected APIs
>Modern applications often involve rich client applications and APIs, such as JavaScript in the browser and mobile apps, that connect to an API of some kind (SOAP/XML, REST/JSON, RPC, GWT, etc.). These APIs are often unprotected and contain numerous vulnerabilities. Read more [here](https://www.owasp.org/index.php/Top_10-2017_A10-Insufficient_Logging%26Monitoring).
* Unvalidated Redirects and Forwards (CWE-601) (Was 2013 Top 10 – Entry 2013-A10)
>Web applications frequently redirect and forward users to other pages and websites, and use untrusted data to determine the destination pages. Without proper validation, attackers can redirect victims to phishing or malware sites, or use forwards to access unauthorized pages. Read more [here](https://www.owasp.org/index.php/Top_10_2013-A10-Unvalidated_Redirects_and_Forwards).
* User Privacy (CWE-359)
>Mishandling private information, such as customer passwords or social security numbers, can compromise user privacy, and is often illegal. Read more [here](https://www.owasp.org/index.php/Privacy_Violation).

## Risk
The OWASP Top 10 focuses on identifying the most serious risks for a broad array of organizations. For each of these risks, they provide generic information about likelihood and technical impact using the following simple ratings scheme, which is based on the [OWASP Risk Rating Methodology](https://www.owasp.org/index.php/OWASP_Risk_Rating_Methodology).

It all boils down to simple formula:

`Risk = Likelihood * Impact`

**Likelihood** is a rough measure of how likely particular vulnerability is to be uncovered and exploited by an attacker. It consists of **Threat Agent Factors** such as skill level, motive, opportunity and size, and **Vulnerability Factors**, which are  Ease of discovery, Ease of exploit, Awareness and Intrusion detection.

When considering the **impact** of a successful attack, it's important to realize that there are two kinds of impacts. The first is the **Technical Impact** on the application, the data it uses, and the functions it provides. The other is the **Business Impact** on the business and company operating the application.

Again, as with Threat Agent Factors, Business Impact can be based only on specific web application. What we need to take into consideration are Financial damage, Reputation damage, Non-compliance and Privacy violation.

**Technical Impact Factors** can be broken down into factors aligned with the traditional security areas of concern: confidentiality, integrity, availability, and accountability.

Ultimately, the business impact is more important.

## Risk Table
The OWASP Top 10 for 2017 is based primarily on 11 large datasets from firms that specialize in application security, including 8 consulting companies and 3 product vendors. This data spans vulnerabilities gathered from hundreds of organizations and over 50,000 real-world applications and APIs. The Top 10 items are selected and prioritized according to this prevalence data, in combination with consensus estimates of exploitability, detectability, and impact.

[[https://github.com/bg-spectres/learning/blob/master/Images/Level3/OWASP/AboutOWASP/owasptop10risktable.png|alt=OWASP top 10 2017 Risk Table]]

If we look at Large Data Sets in [OWASP Top 10 - 2017 Data Call-Public Release.xlsx](https://github.com/OWASP/Top10/blob/master/2017/datacall/OWASP%20Top%2010%20-%202017%20Data%20Call-Public%20Release.xlsx) we can see XSS and SQL Injection are most prevalent vulnerabilities.

[[https://github.com/bg-spectres/learning/blob/master/Images/Level3/OWASP/AboutOWASP/owaspissuespercentage.png|alt=Vulnerabilities By Percentage Found]]

We can compare this table to Vulnerability Likelihood by Class table in [Web Applications Security Statistics Report 2016 published by WhiteHat Security™](https://info.whitehatsec.com/rs/675-YBI-674/images/WH-2016-Stats-Report-FINAL.pdf).

[[https://github.com/bg-spectres/learning/blob/master/Images/Level3/OWASP/AboutOWASP/whitehatbyclass.png|alt=White Hat Vulnerability Likelihood by Call table]]

The Percent Likelihood seen in the graph reflects how likely it is that a site will have a specific class of vulnerability. This is calculated based on the number of sites that have at least one open vulnerability in a given class compared to the total number of active sites under WhiteHat Sentinel service.

We can also take a look at [Acunetix Web Application Vulnerability Report 2016](https://www.acunetix.com/acunetix-web-application-vulnerability-report-2016/). They separated High and Medium Severity Vulnerabilities.

[[https://github.com/bg-spectres/learning/blob/master/Images/Level3/OWASP/AboutOWASP/acunetixhigh.png|alt=Acunetix Vulnerability Table by High Severity]]

[[https://github.com/bg-spectres/learning/blob/master/Images/Level3/OWASP/AboutOWASP/acunetixmedium.png|alt=Acunetix Vulnerability Table by Medium Severity]]

In conclusion, this data should help us understand where we are in Web Application Security regarding popular vulnerabilities, what are most common vulnerabilities and how great of an impact they have.

## Quiz
1. OWASP stands for  
    a. Open Web Application Security Project  
    b. Open Web Awareness Security Program  
    c. Open Web Application System Project  
    d. Open Weakness Application Security Program  

2. Powerful awareness document for web application security made by OWASP is called  
    a. OWASP Top 10  
    b. OWASP Top 20  
    c. OWASP Most Wanted  
    d. OWASP Most Dangerous  

3. Last OWASP Top 10 Project is from  
    a. 2017  
    b. 2018  
    c. 2015  
    d. 2013  

4. What of the following is NOT a property used in Risk Table  
    a. Localization  
    b. Prevalence  
    c. Detectability  
    d. Attack Vector  

5. The most widespread vulnerability is:  
    a. XSS  
    b. Injection  
    c. XXE  
    d. Broken Authentication