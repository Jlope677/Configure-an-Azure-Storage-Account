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

------------------------------------------------------------------------

## Step 6: Review + Create

-   Validated configuration
-   Deployed storage account
-   Verified successful deployment
-   Reviewed networking, encryption, and data protection settings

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

------------------------------------------------------------------------

# 📌 Resume Bullet

Configured a secure Azure Storage Account with geo-redundant storage
(GRS), virtual network access controls, blob versioning, soft delete,
and infrastructure encryption to simulate enterprise-level data
protection and availability architecture.

------------------------------------------------------------------------

# 📷 Screenshots

(Add your screenshots below each section)

Example:

![Create Storage Account](images/create-storage.png)
