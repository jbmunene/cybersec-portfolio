# Network and HTTP Service Enumeration

## 1. Overview

This lab involved conducting network reconnaissance and HTTP service enumeration against an authorized virtual lab target. The objective was to identify exposed services, examine web application behavior, and assess observable information that could assist in understanding the target's attack surface.

## 2. Scope

- **Target:** Isolated VirtualBox lab environment
- **Target IP:** `192.168.56.102`
- **Tools:** Nmap, WhatWeb, Gobuster, curl
- **Testing type:** Network and web service enumeration
- **Authorization:** Testing was limited to my own lab environment.

## 3. Objectives

- Identify exposed network ports and services.
- Determine available web services and technologies.
- Enumerate accessible web paths.
- Examine observable web server responses.
- Identify potential security considerations and recommend improvements.

## 4. Methodology

### 4.1 Port and Service Enumeration

Nmap was used to identify exposed ports and gather service information from the target.

The scan identified the following services:

| Port | Service | Observation |
|---|---|---|
| 80 | HTTP | Apache web server |
| 3306 | MySQL | MariaDB service identified |
| 9876 | HTTP | Xplico web interface |

### 4.2 Web Technology Identification

WhatWeb was used to identify observable web technologies and application characteristics.

The enumeration identified web-related information including Apache, CakePHP-related characteristics and application interface details.

### 4.3 Directory Enumeration

Gobuster was used to identify accessible paths and potential web application directories.

Observed paths included application-related directories and endpoints. Some paths returned redirects, while others returned HTTP error responses.

### 4.4 HTTP Response Analysis

HTTP responses were examined to understand application behavior, including redirects, response codes and accessible resources.

Observed response codes included:

- `200 OK` – successful requests.
- `301` – permanent redirect.
- `302` – temporary redirect.
- `403` – access forbidden.
- `404` – resource not found.

## 5. Findings and Observations

### Finding 1: Exposed Network Services

**Observation:** Multiple network services were accessible on the lab target, including HTTP services and a database service.

**Security consideration:** Exposed services increase the attack surface. Services that are unnecessary or accessible beyond their intended users may increase the risk of unauthorized access.

**Recommendation:**

- Restrict access to services based on operational requirements.
- Apply network segmentation and firewall rules.
- Regularly review exposed services.
- Ensure services are patched and securely configured.

### Finding 2: Web Application Information Disclosure

**Observation:** Web enumeration revealed application-related paths, server information and observable technology characteristics.

**Security consideration:** Information disclosed through server banners, application responses and publicly accessible paths may assist an attacker in profiling an application.

**Recommendation:**

- Minimize unnecessary server and application information disclosure.
- Review accessible directories and endpoints.
- Disable unnecessary directory listing.
- Ensure sensitive resources require appropriate access controls.

### Finding 3: Accessible Web Application Interface

**Observation:** The target exposed a web interface associated with Xplico. Enumeration identified login-related paths and application resources.

**Security consideration:** Web interfaces should be accessible only to intended users and protected by appropriate authentication, authorization and network controls.

**Recommendation:**

- Restrict administrative interfaces to trusted networks.
- Use strong authentication and appropriate access controls.
- Maintain the application and its dependencies.
- Review authentication and access-control configurations.

## 6. Limitations

This exercise was limited to reconnaissance and service enumeration.

The observations documented here do not independently confirm exploitable vulnerabilities. Further authorized testing would be required to validate security weaknesses.

## 7. Conclusion

The exercise demonstrated the use of Nmap, WhatWeb and Gobuster to identify network services, characterize web technologies and enumerate web application paths.

It reinforced the importance of interpreting scan results, distinguishing observations from confirmed vulnerabilities, and recommending security controls based on evidence.

## 8. Ethical Considerations

All testing was performed within an authorized virtual lab environment for educational purposes. No third-party systems were targeted.
