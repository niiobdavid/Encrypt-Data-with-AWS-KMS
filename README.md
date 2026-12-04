<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Encrypt Data with AWS KMS

**Project Link:** [View Project](https://nextwork.ai/projects/716e7f81-84d1-51d6-8945-d4860caebf77)

**Author:** Nii OB

## Video Demonstration

- ### [YouTube: Encrypt Data with AWS KMS | DynamoDB Encryption, IAM & Key Management](https://youtu.be/nLkFO3WU3mg)

---

## Introducing Today's Project!

In this project, I will demonstrate using encryption to secure data. The goal is to create encryption keys with AWS KMS (Key Management Service), encrypt a DynamoDB table's data with that key, then test access using IAM users.

### ✍️ What are we doing in this step?

In this step, I will use AWS KMS to create an encryption key and make myself administrator/ user of that key.

### Tools and concepts

Services I used include AWS KMS (Key Management Service), DynamoDB, AWS IAM. Key concepts I learnt include encryption, database tables, KMS using permission to actions rather than just access to the key itself, and creating a user to test access.

### Project reflection

This project took me approximately 45mins. The most challenging part was understanding how encryption works differently from other access control tools. It was most rewarding to see the test user get access again.

I chose to do this project today to learn about encryption, securing data and how it works. This project showed the foundations of encryption keys and managing access as an admin.

## Encryption and KMS

Encryption is the process of turning original /plaintext data into a secure format. Companies and developers do this to secure their data from unauthorized users. Encryption keys are the secure code that informs an algorithm on how it should encrypt.

AWS KMS is a vault for encryption keys. Key management systems are important because they help secure and manage keys used to encrypt data. Unauthorized access to the key = exposing encrypted data, which puts security at risk.

Encryption keys are broadly categorized as symmetric and asymmetric. I set up a symmetric key because I'll be using the exact same key to encrypt and decrypt my data. Asymmetric keys would be a good choice if I need different keys for encryption and decryption.

![Encryption and KMS](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_a2b3c4d5)

### ✍️ What are we doing in this step?

In this step, I will create a DynamoDB table. This will be the resource that I secure using the encryption key.

## Encrypting Data

My encryption key will safeguard data in DynamoDB, which is a fast and flexible AWS database service. \
DynamoDB is great for applications that need fast access to large amounts of data eg. gaming.

The different encryption options in DynamoDB include AWS-owned (previously called DynamoDB-owned), AWS managed and Customer managed . Their differences are based on who creates and manages the key and whether I have visibility? I selected the customer managed key  (CMK) option to use my previously created KMS key.

### ✍️ What are we doing in this step?

In this step, I will be adding data to the DynamoDB table and testing my access to the encrypted data.

![Encrypting Data](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_q8r9s0t1)

## Data Visibility

Rather than controlling who has access to the key, KMS manages user permissions by controlling the actions that people can do with that key.\
In my case, even if I gave the test user permission to see the key, it would still need permission to decrypt.

Despite encrypting my DynamoDB table, I could still see the table's items because I am a user of the Key. DynamoDB uses transparent data encryption, which means it does the encryption/decryption process for me because it knows I'm authorized.

### ✍️ What are we doing in this step?

In this step, I will create a test user that does not have the permission to encrypt/decrypt with the key. This will help validate whether the encrypted data will still show to unauthorized users.

![Data Visibility](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_c0d1e2f3)

## Denying Access

I configured a new IAM user to validate whether unauthorized users can access encrypted data. The permission policies I granted this user are DynamoDB full access but NOT encryption/decryption permission with AWS KMS.

### ✍️ What are we doing in this step?

In this step, I will try to access my encrypted data as a test (unauthorized) IAM user because I want to validate that this user won't be able to see data that should be encrypted to him.

After accessing the DynamoDB table as the test user, I encountered an access denied error message because my test user has no access to decryption with the key yet. This confirmed that encryption keys can be used to secure data.

![Denying Access](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_w0x1y2z3)

## EXTRA: Granting Access

To let my test user use the encryption key, I made it a key user in the KMS console. My key's policy was updated to allow nextwork-kms-user to encrypt, decrypt, re-encrypt, etc using the key.

Using the test user, I retried accessing the DynamDB table. I observed that the test user can see the data inside again, This confirmed that making it a key user is an effective way to authorize someone to see encrypted data.

Encryption secures data instead of an entire resource or service. I could combine encryption with other access control tools like security groups and permission policies to have 2 layers of security; the resource level and the data level.

![EXTRA: Granting Access](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_feffb2fb8)
