
# OpenSSL

OpenSSL is an open-source toolkit used to work with SSL/TLS certificates, encryption, decryption, and secure communication.

In DevOps, we commonly use OpenSSL to generate private keys, create CSRs, inspect certificates, and troubleshoot SSL/TLS issues.

## 1. What is OpenSSL used for?

| Use Case | Purpose |
|---|---|
| Generate private keys | Create cryptographic keys |
| Generate CSR | Request an SSL certificate from a CA |
| Generate self-signed certificates | Create certificates for testing |
| Inspect certificates | Check expiry, issuer, subject, etc. |
| Verify certificates | Validate certificate chains |
| Test SSL/TLS | Troubleshoot HTTPS connectivity |
| Encrypt/decrypt files | Protect sensitive data |

## 2. Interview Answer

"OpenSSL is an open-source cryptographic toolkit used to generate private keys, create CSRs, manage SSL/TLS certificates, encrypt and decrypt data, and troubleshoot secure communication.

In DevOps, I use it to generate certificates, verify certificate expiry, and troubleshoot HTTPS connectivity."

## 3. Important Note

**Never share or expose your private key** (`private.key`).

Only the CSR and public certificate are normally shared with the Certificate Authority (CA).

In DevOps, we commonly use OpenSSL to generate private keys, create CSRs, inspect certificates, and troubleshoot SSL/TLS issues.

## 1. What is OpenSSL used for?

<img width="1022" height="442" alt="image" src="https://github.com/user-attachments/assets/fd56af41-24c8-4cb9-80cf-2e0c8542f492" />


## 2. Practical OpenSSL commands

```
# OpenSSL Practical Commands

## 1. Check OpenSSL version

# Display the installed OpenSSL version
openssl version

## 2. Generate a private key

# Generate a 2048-bit RSA private key
openssl genrsa -out private.key 2048

## 3. Generate a CSR

# Generate a Certificate Signing Request using the private key
# You will be prompted to enter certificate details such as Common Name
openssl req -new -key private.key -out server.csr

## 4. Generate a self-signed certificate

# Generate a certificate valid for 365 days
openssl req -x509 -key private.key -in server.csr \
-out server.crt -days 365

## 5. View certificate details

# Display certificate information in readable format
openssl x509 -in server.crt -text -noout

## 6. Check certificate expiry date

# Display the certificate's validity end date
openssl x509 -in server.crt -noout -enddate

## 7. Test an HTTPS endpoint

# Establish a TLS connection to a server on port 443
openssl s_client -connect google.com:443 -servername google.com
```

## 3. Understand the certificate workflow



<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/b81642e9-46c2-4a44-b436-2a424506de0b" />


1. Generate a private key.
2. Generate a CSR using that private key.
3. Submit the CSR to a Certificate Authority (CA).
4. The CA issues a signed certificate.
5. Configure the certificate and private key on your server.
6. Clients use the certificate to establish trusted HTTPS connections.

## 4. OpenSSL vs SSL/TLS

| Term    | Meaning                                                                   |
| ------- | ------------------------------------------------------------------------- |
| SSL     | Older protocol for secure communication; deprecated                       |
| TLS     | Modern protocol used to secure network communication                      |
| OpenSSL | Software toolkit that implements TLS and provides cryptographic utilities |

Interview answer:

"OpenSSL is an open-source cryptographic toolkit used to generate private keys, create CSRs, manage SSL/TLS certificates, encrypt and decrypt data, and troubleshoot secure communication. In DevOps, I use it to generate certificates, verify certificate expiry, and troubleshoot HTTPS connectivity."

Important: Never share or expose your private key (`private.key`). Only the CSR and public certificate are normally shared with the Certificate Authority.
