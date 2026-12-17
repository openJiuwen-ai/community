# openJiuwen Open Source Security Design Guide (English)

**Language/Language: [中文](security_design_guild_zh_cn.md) | [English](#openjiuwen-open-source-security-design-guide-english)**

This guide is developed based on widely accepted industry standards and open source best practices, combined with the business evolution of openJiuwen. It is intended to guide developers in module design and help avoid high-risk security design flaws.

## 1. Identification and Authentication

1.1 All machine-to-machine interfaces for cross-network transmission must have an access authentication mechanism, and the authentication process must be performed on the server.
**Notice**: Cross-network interfaces must support identity authentication to prevent spoofing access.

1.2 For each access request that requires authorization, the server must verify whether the user is authorized to perform this operation.
**Notice**: Unauthorized URL access is a typical web security vulnerability. Attackers can easily bypass the permission control to access system resources and use system functions without authorization. To prevent users from directly entering a URL to request and execute pages without authorization, the backend must authenticate the permission of the user who requests the URL.

1.3 The server must validate the size, type, length, and special characters of all data from untrusted sources, and reject any data that fails the validation.
**Notice**: To prevent attackers from intercepting and tampering with requests through a proxy to bypass client-side validation, data validation must be performed on the server.

1.4 Functions that allow access to the system or data while bypassing the security mechanisms (such as authentication, permission control, and logging) are prohibited.
**Notice**: If a product has functions that allow access to the system or data without the security mechanisms, malicious personnel may discover such functions and perform unauthorized operations, which greatly affects the system.

1.5 According to the principle of least privilege, accounts used to run software programs should be low-privilege OS accounts.
**Notice**: Privileged accounts such as root, administrator, and supervisor, or other high-privilege accounts, must not be used to run software programs. Use ordinary accounts instead.

1.6 In multi-tenant scenarios, resources of different tenants (Agents, sessions, memory, knowledge bases, etc.) must be logically isolated, and no interface is allowed to read or write across tenants.
**Notice**: openJiuwen supports multi-tenant resource isolation. If tenant isolation fails, an attacker can access other tenants' Agent configurations and business data by crafting requests, causing lateral privilege escalation.

## 2. Secure Transmission

2.1 Sensitive data (including passwords, batch images, and voice data) or key business data (system prompts, session contexts, memory and knowledge-base data, Agent orchestration configurations, model parameters) must be transmitted across networks using secure transmission protocols or encrypted before transmission.
**Notice**: When data is transmitted across networks, it is vulnerable to theft or tampering by attackers. Therefore, important data must be protected.

2.2 Do not use SSL 2.0, SSL 3.0, TLS 1.0, or TLS 1.1 for secure transmission. TLS 1.2 and TLS 1.3 are recommended.
**Notice**: SSL 2.0 and SSL 3.0 were disabled by IETF in March 2011 and June 2015 respectively due to security issues. In TLS 1.0, the symmetric encryption supports only the RC4 algorithm and the CBC mode of block ciphers. RC4 is considered insecure and disabled by IETF in all TLS versions, and the CBC mode suffers from predictable initialization vectors (IV) and is vulnerable to BEAST attacks. Therefore, TLS 1.2 and TLS 1.3 are recommended.

## 3. Sensitive and Private Data Protection

3.1 Authentication credentials (such as passwords, API keys, and model service tokens) must not be stored in plaintext in the system and must be encrypted. If the plaintext does not need to be restored, use the irreversible PBKDF2 algorithm. If the plaintext needs to be restored, use the AES-256 GCM algorithm.

3.2 By default, personal data of a data subject must not be directly read. If necessary, provide an interface to obtain the data subject's authorization.
**Notice**: Personal data belongs to the data subject. Access and collection require the data subject's consent and authorization.

3.3 By default, data generated during training and inference must not be transferred to a third party. If necessary, provide an interface to obtain the data subject's authorization.
**Notice**: Before transferring personal data of the data subject to a third party, the types of data to be transferred, the transfer purpose, and information about the data recipients must be properly disclosed to the data subject, and consent must be obtained. For openJiuwen, user data such as session contexts, memory, and knowledge-base content must not be transferred to any third party other than the model service provider by default.

3.4 If personal data is to be used for marketing, user profiling, or market surveys, provide an interface to obtain the data subject's authorization, and provide an interface for the data subject to withdraw the authorization at any time.
**Notice**: When personal data is used for profiling and marketing, explicit user authorization is required so that users can freely choose whether their personal data is used for providing basic services. In the EU, profiling and marketing use cases must also inform users of whether personal data is transferred out of the European Economic Area (EEA), the profiling logic, and the consequences of refusing to provide personal data, in addition to the right to object.

3.5 When a user deletes their account or data, interfaces for deleting personal data (session history, memory, knowledge base, etc.) must be provided, and the related data must be effectively removed.
**Notice**: To comply with personal data protection regulations (such as the GDPR "right to be forgotten"), users must be able to delete their personal data, and the deletion must cover backups, caches, and persistent storage.

## 4. Encryption Algorithm and Key Management

4.1 Do not use proprietary or non-standard cryptographic algorithms.
**Notice**: Proprietary, non-standard cryptographic algorithms must not be used in products. On the one hand, the security strength of algorithms designed by non-cryptographic professionals is hard to guarantee. On the other hand, such algorithms have not been analyzed and validated by the industry and may contain unknown defects. This design also violates the open and transparent security design principle. It is recommended to use common open-source cryptographic components such as OpenSSL and OpenSSH.

4.2 Do not use insecure cryptographic algorithms. Strong cryptographic algorithms are recommended.
**Notice**: With the development of cryptographic technologies and improvements in computing capability, some algorithms are no longer suitable, such as the insecure symmetric algorithms DES and RC4, the insecure asymmetric algorithm RSA-1024, the insecure hash algorithms SHA-0, SHA-1, MD2, MD4, and MD5, and the insecure key-agreement algorithm DH-1024. AES-256, RSA-3072, SHA-256, PBKDF2, or stronger algorithms are recommended instead.

4.3 Keys used to encrypt data must not be hard-coded.
**Notice**: Keys must be replaceable to prevent disclosure risks caused by long-term use. API keys and tokens for third-party model services must likewise not be hard-coded; deliver them via environment variables, key management services, or encrypted configuration.

4.4 Random numbers used in cryptographic algorithms must be cryptographically secure.
**Notice**: Random numbers are used for generating IVs, salts, and keys — all of which are cryptographic purposes. Insecure random numbers make keys and IVs partially or entirely predictable. Cryptographically secure random numbers must be unpredictable.

4.5 Keys must be generated using a cryptographically secure random number generator.
**Notice**: If a key is generated by a random number generator, the generator must be secure. Insecure generators may produce predictable keys. For example, use RAND_bytes of the OpenSSL library, the /dev/random device interface on Linux, java.security.SecureRandom in the JDK, or the RNG module in the Trusted Platform Module (TPM).

## 5. Security Document

5.1 All newly added public function interfaces, RESTful interfaces, local function interfaces, command-line interfaces for cross-network communication, and the default usernames/passwords used for identity authentication must be described in the low-level design (LLD) document.
**Notice**: All the newly added interfaces listed above must be described in the LLD document to help users better understand the corresponding modules.

5.2 External communication connections must be necessary for system running and maintenance. All communication ports used must be described in the LLD document, and dynamic listening ports must be limited to a reasonable range.
**Notice**: If external communication ports are not documented, user security configuration may be affected.

## 6. Agent and LLM Security

6.1 Inputs to large language models must be protected against prompt injection: untrusted external content (web search results, documents, user messages, tool outputs, etc.) must not be concatenated directly into system prompts. Isolation markers and instruction filtering should be used to mitigate indirect prompt injection.
**Notice**: Attackers can plant malicious instructions in external content to induce the Agent into unintended actions (leaking context, invoking sensitive tools, bypassing permissions). This is one of the most typical threats to LLM applications.

6.2 Agent invocations of tools/plugins/MCP must follow the principle of least privilege. Sensitive operations (file writing, command execution, outbound network access, payments, etc.) must require user confirmation or whitelist authorization before execution.
**Notice**: Agents can invoke tools autonomously. Without permission control over tool calls, attackers can use injected instructions to make the Agent perform high-risk operations such as deleting files or exfiltrating data.

6.3 When an Agent executes untrusted code or untrusted tools, it must run in an isolated sandbox with restricted access to the file system, network, processes, and system calls.
**Notice**: openJiuwen provides a system-level security isolation sandbox. Custom plugins, code interpreters, and similar scenarios without isolation allow malicious code to escape and compromise the host environment.

6.4 LLM outputs must be validated and filtered before being handed to downstream tools or presented to users, to prevent executable content, malicious links, or sensitive information embedded in the output from causing harm.
**Notice**: Model output is untrusted and may be influenced by indirect injection. Executing commands or code generated by the model without validation is equivalent to executing untrusted input.

6.5 Distributed artifacts such as Skills and plugins must have their origin and integrity verified (e.g., signature or hash verification) to prevent tampering or malicious replacement (supply-chain poisoning).
**Notice**: If distribution channels such as SkillHub lack integrity verification, attackers can replace artifacts with malicious logic, affecting all users who download them.

6.6 Autonomous Agent behaviors must be recorded in audit logs, and critical operations (tool invocations, file modifications, outbound requests, etc.) must be traceable.
**Notice**: Audit logs are essential for determining the impact scope and tracing attack paths during security incidents. Without auditing, incidents cannot be reviewed or attributed.
