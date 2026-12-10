# e-Mudhra Incident — Summary

<img width="825" height="327" alt="image" src="https://github.com/user-attachments/assets/1d4a1b00-119e-4757-88dc-65338e84fba8" />


- **HTTPS/TLS** is used to secure websites.
- pink bank will create a public key and private key using OpenSSL. public key we can expose it
- Now take the public key and take the domain, we would sign using the CSR
- The CSR is sent to a **Certificate Authority (CA)** such as Let's Encrypt, Google Trust Services, or e-Mudhra.
- The CA uses its **private key** to sign and issue the TLS certificate.
- Browsers trust specific CAs. Therefore, if a CA's private key is compromised, an attacker could potentially create a **fake certificate** for a fraudulent website.
- In the incident described, **eight e-Mudhra intermediate CA private keys** were reportedly found to be insufficiently protected and potentially recoverable through repeated iterations.
- An attacker with a compromised CA private key could create a certificate for a fake website that the browser might recognize as trusted.
- This is particularly dangerous for unfamiliar websites because users often rely on the browser's **"connection secure"** indication rather than verifying the certificate themselves.
- Browsers subsequently reviewed and addressed the affected e-Mudhra certificates.
- **For end users:** there is not much they can directly control because browser trust is managed by browsers and operating systems. The practical advice is to check the website/domain carefully and watch for other red flags.

## Key Takeaway

```text
Website
   ↓
Public Key + Private Key
   ↓
CSR
   ↓
Certificate Authority (CA)
   ↓
TLS Certificate
   ↓
Browser trusts CA
   ↓
HTTPS connection
```

The critical security point is:

> **If a trusted CA's private key is compromised, attackers may be able to create certificates that browsers trust.**


No. **When a browser trusts a CA, it does NOT mean the browser has the CA's private key.**

It means the browser trusts the CA's **public key**, which is included in the CA's root certificate.

Let's understand the process.

### **1. Certificate creation process**

1. Website generates a public key and private key.
2. Website creates a CSR (Certificate Signing Request) containing its public key and domain information.
3. Website sends the CSR to a Certificate Authority (CA).
4. CA verifies the domain ownership and other requirements.
5. CA signs the website's certificate using the CA's private key.
6. Website receives the signed TLS certificate.

### **2. What does the browser trust?**


<img width="737" height="318" alt="image" src="https://github.com/user-attachments/assets/767b3813-7085-48d9-a9d8-0c1675e80bc4" />


### **3. How does browser verification work?**

When you visit `https://example.com`:

1. Browser receives the website's TLS certificate.
2. Browser checks whether the certificate was signed by a trusted CA.
3. Browser uses the CA's public key (directly or through a certificate chain) to verify the digital signature.
4. Browser checks domain name, validity period and other certificate requirements.
5. If verification succeeds, the browser proceeds with the TLS handshake.

### **4. Remember this for interviews**

| Key                 | Purpose                                                                  |
| ------------------- | ------------------------------------------------------------------------ |
| Website private key | Proves possession of the website's private key during TLS authentication |
| Website public key  | Included in the website's certificate                                    |
| CA private key      | Signs website certificates                                               |
| CA public key       | Verifies CA signatures                                                   |

**Important:** The browser never needs the CA's private key. It only needs the CA's trusted public key to verify certificate signatures.

Think of it this way:

- Private key = Used to sign.
- Public key = Used to verify.
