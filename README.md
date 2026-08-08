# APPLICATION-SECURITY:AUTOMATED-AUTHENTICATION-BYPASS-Brute-Force-.
How thread actors can capture web traffic and used them to automate scripts and bypass authentication through brute force in web applications that are not well configured.Utilizing capabilities of  linux operating system & windows.
* Vulnerability Category: Broken Authentication (OWASP A01:2021)
* Target Environment: Port SwiggerWeb Security 
* Core Tools Used: Burp Proxy, Burp Intruder (Sniper Attack)
## METHODOLOGY & EXECUTION.
* **TRAFFIC CAPTURE:** Intercepted a baseline `POST /login` authentication request using Burp Proxy to capture the foundational HTTP parameter structure.
* **USERNAME ENUMERATION:** Loaded the target request template into Burp Intruder, marked the username parameter, and executed a targeted wordlist attack. Isolated the valid username by identifying a unique response length anomaly (200 OK vs distinct length variations).
* **PASSWORD BRUTE-FORCE:** Positioned the discovered username as a static variable and designated the password field as the active injection point. Mounted a secondary Sniper attack utilizing a password payload wordlist.
### ANALYSIS.
Identified the winning credential payload via an automated response delta tracking mechanism. The valid credential triggered a distinct HTTP 302 Redirect status code, confirming a successful application routing change to the authenticated state.
#### IMPACT & REMEDIATION.
* **Impact:** Flawed authentication allows external threat actors to guess account credentials systematically, resulting in complete account takeover.
* **Remediation:** Implement strict IP/Account rate-limiting safeguards, integrate robust Multi-Factor Authentication (MFA), and configure generic authentication error responses to prevent user enumeration.
