# 📦 Azure Storage Account Lab

## Create and Configure an Azure Storage Account (Secure & Production-Ready)

------------------------------------------------------------------------

## 🔎 Lab Overview

In this hands-on lab, I created and configured an Azure Storage Account
using the Azure Portal.

Rather than deploying with default settings, I configured:

-   Geo-redundant storage (GRS)
-   Virtual network access controls
-   IP restrictions
-   Blob versioning
-   Soft delete
-   Infrastructure encryption

This lab strengthened my understanding of storage architecture, security
hardening, and data resilience in Azure.

------------------------------------------------------------------------

## 🎯 Learning Objectives

-   Create a Storage Account in Azure
-   Configure redundancy for high availability
-   Restrict network access using VNets and IP rules
-   Enable data protection mechanisms
-   Implement encryption at rest (double encryption)
-   Review and validate deployment settings

------------------------------------------------------------------------

# 🛠️ Step-by-Step Implementation

------------------------------------------------------------------------

## Step 1: Create a Resource

From the Azure Portal home screen:

-   Click **Create a resource**
-   Search for **Storage account**
-   Select **Storage account (Microsoft)**
-   Click **Create**
![VM1](https://github.com/user-attachments/assets/9890aabf-edef-41de-bb38-0182084a562f)
![VM2](https://github.com/user-attachments/assets/c044b81f-1148-485d-90b2-f99a249234df)
![VM3](https://github.com/user-attachments/assets/25273c4d-6916-471f-a701-1af537bbc09c)
![VM4](https://github.com/user-attachments/assets/fdaf8e71-40ec-42ea-8ea9-8f55ff58a78e)


### Why This Matters

Storage Accounts are the foundation of Azure data services. They
support:

-   Blob storage (objects)
-   File shares
-   Queues
-   Tables

Everything from backups to web apps relies on storage.

------------------------------------------------------------------------

## Step 2: Configure Basics

### Configuration:

-   Subscription: Surf City Boats
-   Resource Group: ProdRG
-   Storage Account Name: `scbstorage12345`
-   Region: East US
-   Performance: Standard
-   Redundancy: **Geo-redundant storage (GRS)**


![VM5](https://github.com/user-attachments/assets/58e75c99-4cba-488f-8498-8a7120a711ce)
![V6](https://github.com/user-attachments/assets/385d260e-a636-4c9f-b350-06604c3592cc)
![VM7](https://github.com/user-attachments/assets/257aa3a2-9969-4ec7-959e-5a94b2b4a9ae)
![VM8](https://github.com/user-attachments/assets/b143fd07-e189-4562-9d91-881faa6776bc)




### 🌎 Why I Selected GRS

GRS replicates data:

-   3 copies in primary region
-   3 copies in a secondary region

This protects against:

-   Regional outages
-   Disaster scenarios
-   Data center failures

This simulates production-level availability design.

------------------------------------------------------------------------

## Step 3: Configure Networking

### Selected:

-   Enable public access from selected virtual networks and IP
    addresses\
-   Selected Virtual Network: `vNet-Prod`\
-   Microsoft network routing

![VM9](https://github.com/user-attachments/assets/165653a6-c32e-4d42-9621-3b2374de0c71)
![VM10](https://github.com/user-attachments/assets/7a11ae1f-d2fe-485e-b9c7-03df06df23e9)
![VM11](https://github.com/user-attachments/assets/e8ddc967-d394-44bb-8e48-6b7065e765a3)


### 🔐 Why This Is Important

Instead of allowing open internet access, I restricted storage access
to:

-   A specific VNet
-   Approved IP addresses

This follows Zero Trust principles and demonstrates defense-in-depth
architecture.

------------------------------------------------------------------------

## Step 4: Configure Data Protection

### Enabled:

-   Soft delete for blobs (7 days)
-   Soft delete for containers (7 days)
-   Blob versioning

![VM12](https://github.com/user-attachments/assets/e4981c09-7404-4f6f-9782-976aed7e4ede)

### 🛡️ Why This Matters

These features protect against:

-   Accidental deletion
-   Ransomware overwrite attacks
-   User mistakes
-   Malicious internal actions

Blob versioning allows recovery of previous versions and provides audit
visibility into changes.

------------------------------------------------------------------------

## Step 5: Configure Encryption

### Selected:

-   Microsoft-managed keys (MMK)
-   Enabled infrastructure encryption

### 🔒 Why Infrastructure Encryption?

Azure already encrypts data at rest. Infrastructure encryption adds:

-   A second layer of encryption
-   Separate encryption boundary

Often required for compliance-focused environments.

![VM13](https://github.com/user-attachments/assets/01a1da83-9fea-4747-a42f-5cc1ec419ae2)


------------------------------------------------------------------------

## Step 6: Review + Create

-   Validated configuration
-   Deployed storage account
-   Verified successful deployment
-   Reviewed networking, encryption, and data protection settings

![VM14](https://github.com/user-attachments/assets/aa1c872c-815c-446b-9878-4afaf35e587b)
![VM15](https://github.com/user-attachments/assets/7e479f2b-48a8-4125-b123-47b8c9da58af)


------------------------------------------------------------------------

# 🧠 What I Learned

-   Redundancy is about business continuity, not just backups.
-   Security is layered: network controls + encryption + versioning.
-   Default settings are not always production-ready.
-   Storage accounts are critical security boundaries in cloud
    environments.

------------------------------------------------------------------------

# 💼 Skills Demonstrated

-   Azure Portal deployment
-   Storage account configuration
-   Virtual network integration
-   Network access restrictions
-   Data resilience planning
-   Encryption implementation
-   Security-first cloud design

