# Information Gathering CTF 1

## 1. General Information

- **Platform:** INE
- **Machine:** Assessment Methodologies: Information Gathering CTF 1
- **Difficulty:** Undetermined
- **Objective:** Focus on information-gathering and reconnaissance techniques to assess a target website. Participants will explore various aspects of the website to identify **potential vulnerabilities, sensitive files, and misconfigurations**.
- **Target IP:** Unknown
- **Operating System:** Unknown
- **Date:** 2026-12-22
- **Status:** Completed

---

## 2. Scope and Methodology

**Target IP:** Unknown

**Target Domain:** target.ine.local

**Applications and Services:** Unknown

**Authorized Assets:** target.ine.local and its corresponding IP address

**Out of Scope:** Vulnerability exploitation, denial-of-service attacks, and services or systems outside the defined scope.

**Assessment Type:** Black-Box

**Methodology:** Penetration testing methodology based on information-gathering techniques, including passive and active reconnaissance.

---

## 3. Lab Environment

**Attacking Machine:** Kali Linux

**Operating System:** Linux

---

## 4. Reconnaissance

**Objective:** Apply reconnaissance techniques and capture the following flags:

- **Flag 1:** This tells search engines what to avoid and what not to avoid.
- **Flag 2:** Which website is running on the target, and what is its version?
- **Flag 3:** Directory browsing can reveal where files are stored.
- **Flag 4:** An overlooked backup file in the web root can be problematic if it reveals sensitive configuration details.
- **Flag 5:** Certain files may reveal something interesting when mirrored.

### Step 1

**Tools Used:** Firefox, cURL

**Command Executed:**

```bash
curl -i http://target.ine.local/robots.txt
```

**Results Obtained:** **FLAG 1**

**Interpretation:**

The task suggests that Flag 1 is related to the functionality that tells search engines what they should or should not avoid when crawling a website. Therefore, the `robots.txt` file provides exactly this functionality.

This file does not restrict access to directories that it excludes from automatic indexing. Sensitive directories listed in it may still be accessible.

Inspecting this file is also one of the initial steps in website reconnaissance.

---

## 5. Enumeration

### Step 2: Port Scanning

**Objective:** Identify open ports and services running on the target.

**Tool:** Nmap

**Command Executed:**

```bash
sudo nmap -A target.ine.local
```

**Results Obtained:**

| Port | State | Service | Version |
|---|---|---|---|
| 80/tcp | Open | HTTP | Apache httpd 2.4.41 (Ubuntu) |

Additional Nmap findings:

```text
http-generator: WordPress 6.5.3 - FLAG 2
http-server-header: Apache/2.4.41 (Ubuntu)
http-robots.txt: 1 disallowed entry
/wp-admin/
http-title: INE
```

**Interpretation:**

Regarding Flag 2, the task asks which technology is running on the target. To identify the technologies running on a target, I used Nmap with the `-A` option to perform a more comprehensive scan and gather as much information as possible about the target's exposed services and technologies, including open ports, services, versions, and operating system information.

### Step 3: Web Enumeration

**Objective:** Identify hidden directories, exposed files, and investigate mirrored website resources.

**Tools Used:** Gobuster, Firefox, cURL, HTTrack

**Commands Executed:**

```bash
# 1. Enumerate directories on the main website
gobuster dir -u http://target.ine.local -w /usr/share/wordlists/dirb/common.txt

# 2. Enumerate directories inside wp-content
gobuster dir -u http://target.ine.local/wp-content -w /usr/share/wordlists/dirb/common.txt
```

Access the following URL using Firefox:

```text
http://target.ine.local/wp-content/uploads
```

```bash
# 3. Search for backup and other potentially sensitive file extensions
gobuster dir -u http://target.ine.local -w /usr/share/wordlists/dirb/common.txt -x bak,old,backup,save,orig,zip,tar,gz,sql,swp

# 4. Inspect the backup file using cURL
curl -i http://target.ine.local/wp-config.bak

# 5. Mirror the website using HTTrack
httrack http://target.ine.local
```

**Results Obtained:**

- **FLAG 3:** Found in the `flag.txt` file indexed under the `/uploads` directory.
- **FLAG 4:** Found in the `wp-config.bak` file.
- **FLAG 5:** Found in the `xmlrpc0db0.php` file identified through website mirroring.

**Interpretation:**

Regarding Flag 3, the task suggests exploring the website's directories.

To discover directories within a domain, I used Gobuster against the main website URL with the `common.txt` wordlist. This revealed directories such as `/wp-admin`, `/wp-content`, and `/wp-includes`.

After investigating each discovered directory using Firefox, I did not find any flags on the main pages or in their HTML source code. This led me to enumerate the discovered directories further in search of subdirectories and investigate relevant findings using Gobuster and the same wordlist.

While enumerating the `/wp-content` directory, I discovered the `/uploads` subdirectory. When accessed through Firefox, this directory exposed a `flag.txt` file containing Flag 3.

Next, I expanded the enumeration process by using Gobuster with the same wordlist to search for backup files in the website's root directory.

After analysing the results, I identified the `/wp-config.bak` file, which had a backup extension and returned HTTP status code `200`. This indicated that the resource was accessible and its contents were being exposed.

When I attempted to access the file through Firefox, no relevant content was displayed in the browser or its HTML source. Therefore, I used cURL to retrieve the HTTP response and inspect the file's contents, which revealed Flag 4.

Regarding Flag 5, the task suggests performing website mirroring.

After mirroring the website, I inspected the downloaded content and identified the `xmlrpc0db0.php` file in the root directory.

PHP files and resources exposed through a website's mirroring process may provide useful information about the application's internal structure, API keys, internal paths, authentication logic, and other implementation details. Therefore, I decided to investigate this file further.

Flag 5 was found in its contents.

This discovery demonstrates how website mirroring can help identify resources that may not be immediately visible through normal website navigation.

---

**Operating System Detection:** Linux

**Identified Users:** None identified

**Relevant Findings:**

---

## 6. Vulnerability Analysis

**Potential Vulnerabilities:**

- Information disclosure through an accessible backup file.
- Potentially insecure directory listing configuration.
- Possible exposure of sensitive information through an exposed PHP resource.

**Affected Component:**

**Evidence:**

**Hypothesis:**

**Validation Method:**

**Potential Impact:**

**Hypothesis:**

---

## 7. Exploitation (OUT OF SCOPE)

**Attack Vector:**

**Tool:**

**Command/Payload:**

**Result:**

**Evidence:**

**Justification for the Chosen Technique:**

---

## 8. Privilege Escalation (NOT APPLICABLE)

**Initial User:**

**Final User:**

**Vulnerability:**

**Technique Used:**

**Privileges Obtained:**

**Privilege Escalation Evidence:**

---

## 9. Impact and Recommendations

**Technical Impact:** To be assessed.

**Impact on Confidentiality:**

- **Exposed directory listing:** Disclosure of the server's directory structure and stored files.
- **Accessible backup file:** Potential exposure of configuration details and sensitive information.
- **Exposed PHP file:** Potential disclosure of internal application information.

**Impact on Integrity:** To be assessed.

**Impact on Availability:** To be assessed.

**Security Recommendations:**

- **Exposed directory listing:** Disable directory listing when it is not required.
- **Accessible backup file:** Remove backup files from the web root and restrict access to sensitive resources.
- **Exposed PHP file:** Implement appropriate access controls.

---

## 10. Flags

- **Flag 1:** Obtained
- **Flag 2:** Obtained
- **Flag 3:** Obtained
- **Flag 4:** Obtained
- **Flag 5:** Obtained

---

## 11. Lessons Learned

**New Knowledge:**

**Challenges Encountered:**

**Mistakes Made:**

**Areas for Improvement:**

---

## 12. References

**Documentation:**

**CVE:**

**Other Resources:**

- Nmap Reference Guide
- Gobuster - Kali Linux Tools
- cURL Documentation

---

## 13. Conclusion

This CTF is not just about capturing flags, but about understanding the reasoning behind information-gathering and reconnaissance techniques when assessing a website and identifying critical information that could assist in potential exploitation.

The challenge demonstrated the importance of following a structured reconnaissance methodology, interpreting the information obtained, and using each discovery to determine the next logical step in the assessment process.
