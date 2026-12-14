# CS 305 Software Security: Artemis Financial

**Artifact:** [Practices for Secure Software Report](Practices_for_Secure_Software_Report.docx) (Project Two)

This report documents how I refactored Artemis Financial's Spring Boot web application to add secure communications (HTTPS with a self-signed certificate), a SHA-256 checksum for data verification, and static and functional security testing.

## Reflection

### Who was the client, and what did they need?
Artemis Financial is a consulting company that builds individualized financial plans covering savings, retirement, investments and insurance. It wanted to modernize its public web application and protect its clients' financial data. Specifically, it needed a way to verify that data sent through the application arrives unaltered, in the form of a checksum, and it needed that data to travel over a secure, encrypted connection.

### What did I do well, and why does secure coding matter?
I was thorough. I did not stop at what the assignment asked for. When I scanned the original code base, I found that its framework, Spring Boot 2.2.4, was end of life and bundled libraries with many published vulnerabilities. Even after a first upgrade, the dependency-check report still flagged known CVEs in Spring, Tomcat, Jackson and Log4j, so I upgraded again until the scan came back clean. Secure coding matters because a single weakness can expose client data. For a financial company, a breach means financial loss, regulatory penalties and a loss of client trust that is very hard to win back. Building security in from the start is far cheaper than repairing the damage after an incident, and it shows clients that the company takes their data seriously.

### What was challenging or helpful?
The most challenging part was the dependency-check results. Fixing my own code was straightforward, but the vulnerabilities were in third-party libraries I had never touched. I learned that "my code is correct" is not the same as "my application is secure". The most helpful part was the vulnerability assessment process flow diagram. It gave me a checklist of areas (cryptography, client/server, APIs, code error, input validation, code quality) so I reviewed the whole application instead of only the part I changed.

### How did I increase layers of security, and how would I assess vulnerabilities in the future?
I added security in layers, so that one failure does not expose everything:
1. **Transport:** converted HTTP to HTTPS with a 2048-bit RSA certificate and allowed only TLS 1.2 and 1.3.
2. **Integrity:** added a SHA-256 checksum so clients can verify the data they receive.
3. **Configuration:** hid stack traces and error details from users, and moved the keystore password into an environment variable instead of hard-coding it.
4. **Dependencies:** upgraded to a supported framework with no known vulnerabilities.

In the future I would keep using the OWASP dependency-check tool in every build, along with the OWASP Top 10 and the NIST National Vulnerability Database to judge how severe each finding is. I would choose a mitigation by weighing the CVSS severity score against how the vulnerable component is actually used in the application.

### How did I make sure the code was functional and secure?
I wrote unit tests that check the checksum against the official NIST SHA-256 test vector, confirm that changing one character changes the checksum, and start the full HTTPS server. I also ran the application and confirmed the checksum in a browser at `https://localhost:8443/hash`, and I checked the value independently with the `sha256sum` command-line tool. After refactoring, I re-ran the OWASP dependency-check scan to make sure I had not introduced new vulnerabilities. The final report showed 56 dependencies scanned and 0 vulnerabilities found. I also reviewed the code by hand for syntax, logic and security problems.

### What resources, tools or practices will help me in the future?
- The **OWASP dependency-check** Maven plug-in, for finding vulnerable libraries automatically
- **Java keytool**, for creating keystores and certificates
- Java's built-in **MessageDigest** API, instead of writing my own cryptography
- The **OWASP Top 10** and **NIST** guidance (FIPS 180-4 for SHA-256)
- The habit of testing after every change, and keeping secrets out of source code

### What would I show future employers?
I would show this report and the refactored application as evidence that I can find security vulnerabilities, fix them with industry-standard techniques, and prove the fixes work. It demonstrates that I can configure HTTPS and certificates, apply cryptographic hashing correctly, use static analysis tools to manage dependency risk, and explain technical security decisions clearly to a client.
