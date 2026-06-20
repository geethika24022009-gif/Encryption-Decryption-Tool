# Secure File Encryption and Decryption Tool
## Complete Project Explanation from Scratch

---

# 1. What is Encryption?

Encryption is the process of converting readable data (plaintext) into an unreadable format (ciphertext) so that unauthorized users cannot access the information.

Example:

Original Text:
```
My Password = 12345
```

Encrypted Text:
```
gAAAAABoXxYx8Jf....
```

Only someone with the correct key or password can convert the encrypted text back to its original form.

---

# 2. Why Do We Need Encryption?

Encryption is used to:

- Protect confidential files
- Secure personal documents
- Prevent unauthorized access
- Safeguard financial information
- Store sensitive data safely

Real-world examples:

- WhatsApp messages
- Online banking
- Cloud storage systems
- Password managers

---

# 3. Project Objective

The goal of this project is to build a Python application that can:

1. Encrypt files securely
2. Decrypt encrypted files
3. Use a generated secret key
4. Use a user-provided password
5. Protect files from unauthorized access

---

# 4. Technologies Used

## Python

Python is used because it provides powerful libraries for cryptography.

## Cryptography Library

Installation:

```bash
pip install cryptography
```

This library provides:

- Fernet Encryption
- Key Generation
- Secure Random Values
- Password-Based Key Derivation

---

# 5. Understanding Fernet Encryption

Fernet is a secure encryption method provided by the cryptography package.

Features:

- AES Encryption
- Authentication
- Tamper Detection
- Easy Implementation

Example:

```python
from cryptography.fernet import Fernet

key = Fernet.generate_key()
cipher = Fernet(key)

encrypted = cipher.encrypt(b"Hello")
decrypted = cipher.decrypt(encrypted)
```

---

# 6. Project Architecture

User File
    |
    V
Encryption Module
    |
    +---- Secret Key Method
    |
    +---- Password Method
    |
    V
Encrypted File

For decryption:

Encrypted File
      |
      V
Decryption Module
      |
      V
Original File

---

# 7. Key-Based Encryption

In this approach:

1. Generate a secret key
2. Save it as secret.key
3. Use the key for encryption
4. Use the same key for decryption

Generate Key:

```bash
python script.py -g
```

Output:

```text
secret.key created successfully
```

---

# 8. Password-Based Encryption

Instead of storing a key:

- User enters a password
- Password is converted into a cryptographic key
- PBKDF2-HMAC-SHA256 is used

Advantages:

- No need to store key files
- Easier for end users

---

# 9. Salt in Cryptography

A salt is a random value added to passwords before generating encryption keys.

Purpose:

- Prevent rainbow table attacks
- Make identical passwords generate different keys

Example:

Password:
```
Admin123!
```

Salt:
```
A7B91C3D...
```

Generated key becomes unique.

---

# 10. Encryption Process

Step 1:
Read file contents

Step 2:
Generate encryption key

Step 3:
Encrypt data

Step 4:
Save encrypted file

Output:

```text
report.pdf.encrypted
```

---

# 11. Decryption Process

Step 1:
Read encrypted file

Step 2:
Load key/password

Step 3:
Decrypt contents

Step 4:
Save original file

Output:

```text
report.pdf.decrypted
```

---

# 12. Command Line Usage

Generate Key:

```bash
python script.py -g
```

Encrypt:

```bash
python script.py -e -k file.txt
```

Decrypt:

```bash
python script.py -d -k file.txt.encrypted
```

Password Encryption:

```bash
python script.py -e -p file.txt
```

Password Decryption:

```bash
python script.py -d -p file.txt.encrypted
```

---

# 12a. Graphical User Interface (GUI)

A CustomTkinter-based GUI is included in the `Frontend/` folder, so you don't have to use the command line.

Run it with:

```bash
python Frontend/main.py
```

The GUI lets you browse for a file and encrypt/decrypt it using either the stored secret key or a password, the same way the command-line tool does.

---

# 13. Security Features

- Strong Encryption
- Password Validation
- Random Salt Generation
- Secure Key Storage
- Authentication Protection

---

# 14. Limitations

Current Version:

- Processes one file at a time
- Loads entire file into memory
- No batch processing

---

# 15. Future Enhancements

Possible improvements:

- Folder Encryption
- Batch Encryption
- Cloud Backup
- File Integrity Verification
- Drag-and-Drop Interface

---

# 16. Learning Outcomes

After completing this project, students will understand:

- Cryptography Fundamentals
- Encryption and Decryption
- Fernet Algorithm
- PBKDF2 Key Derivation
- Password Security
- File Handling in Python
- Command Line Applications

---

# 17. Conclusion

This project demonstrates how modern cryptographic techniques can be used to protect sensitive files. By implementing both key-based and password-based encryption, the system provides flexibility, security, and practical exposure to cybersecurity concepts.

This makes it an excellent beginner-to-intermediate cybersecurity project for students learning secure software development.
