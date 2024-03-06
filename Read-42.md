### Pass the Hash with Mimikatz

* Why this topic matters as it relates to what you are studying in this module.

Understanding how to defend against Mimikatz attacks is crucial for organizations because these attacks represent a significant threat to cybersecurity. Mimikatz is a widely-used tool by cybercriminals to steal credentials and escalate privileges within networks, enabling them to access sensitive information, compromise systems, and carry out further malicious activities such as data exfiltration or ransomware attacks.

1. **Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.**

 * Pass-the-Hash 
 * Pass-the-Ticket
 * Over-Pass-the-Hash
 * Pass-the-Cache
 * Pass-the-Certificate
 * Over-Pass-the-Certificate

Mimikatz's Pass-the-Hash (PtH) attack is a cunning method where it doesn't need to crack plaintext passwords but instead extracts hashed passwords stored in a system's memory. These hashes can then be used to authenticate as legitimate users on the network, granting access to sensitive resources without needing the actual passwords. On the other hand, Pass-the-Ticket (PtT) takes advantage of Kerberos tickets stored in memory after user authentication.  

2. **What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.**

Regular password changes, strong authentication mechanisms like multi-factor authentication (MFA), and limiting user privileges can significantly mitigate the impact of credential theft. Implementing specialized solutions like Credential Guard and privileged access management (PAM) can further fortify against Mimikatz-like techniques. 

## Work Cited

Updated: 12/21/2018, J. P. (2018, December 21). What is Mimikatz: The Beginner’s Guide | Varonis. Inside out Security. https://www.varonis.com/blog/what-is-mimikatz

## Things I want to know more about