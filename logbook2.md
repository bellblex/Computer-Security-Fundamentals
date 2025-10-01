# CVE-2017-1000060

## Identification
- **Product:** EON is an OpenSource solution combining pragmatic ITIL usage and a technological interface allowing their workaday application.  
- **Vulnerability:** SQL injection in `logout.php` allowing unsanitized SQL command construction.  
- **Impact:** Remote root access via exploitation and abuse of `snmpd`<sup>1</sup> permissions, after authentication, through the `sessions` table.  
- **Relevant systems:** Linux servers running Eonweb; `snmpd`<sup>1</sup>(); the underlying SQL database; the web interface.


---

## Cataloging
- **Reporter:** Dany Bach ([@ddxhunter], rioru.github.io).  
- **Timeline:** 2017-02-01 initial discovery; 2017-03-14 public disclosure (authenticated SQLi and RCE); 2017-03-27 vendor notified; 2017-03-28 PoC, CVE request, vendor acknowledged.  
- **Severity:** Any remote unauthenticated attacker could fully compromise an Eonweb server — *Critical* (CVSS 3.0 Base 10.0; Temporal 9.7).  



---

## Exploit
- SQL injection in `logout.php` via GET parameter `type`.  
- Manual exploitation via crafted GET requests.  
- Automation script in Python for automated data extraction.  
- Public demonstration available in Dany Bach’s GitHub repository.

---

## Attacks 
- Unauthorized reading and modification of the database.  
- Privilege escalation enabling access to all monitoring tools available in EON.  
- No large-scale campaign registered; exploited successfully in a penetration test.  
- Potential full system compromise when chained with `snmpd` abuse.

---

## Correction 
- **Patch:** Update EyesOfNetwork to patched version or apply prepared statements in `logout.php`.  
- **Workaround:** Block public access to Eonweb and disable `admin_files`.  
- **Mitigation:** Remove `NOPASSWD`, restrict `snmpd`, and implement strict input validation.  
- **Post-patch verification:** Run PoC/SQLi scanner, attempt to retrieve `session_id`, reload `snmpd`.

---
 **snmpd**<sup>1</sup>: An SNMP agent which binds to a port and awaits requests from SNMP management software. Upon receiving a request, it processes the request(s), collects the requested information and/or performs the requested operation(s), and returns the information to the sender.

 **CVSS Vector**<sup>2</sup>: The CVSS Base and Temporal scores are represented both as numeric values and a vector string that concisely expresses attack vector, complexity, privileges, scope, and impact.

## Bibliography
- https://www.cvedetails.com/cve/CVE-2017-1000060/  
- https://www.eyesofnetwork.com/en  
- https://rioru.github.io/pentest/web/2017/03/28/from-unauthenticated-to-root-supervision.html  
- https://linux.die.net/man/8/snmpd  
- https://docs.qualys.com/en/vm/latest/setup/cvss_vector_strings.htm