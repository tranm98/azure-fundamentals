# Azure Static Website Hosting

**Category:** Azure Fundamentals | Azure Storage  
**Service:** Azure Blob Storage  
**Project Type:** Hands-on Lab

## Project Overview

In this lab, I used Microsoft Azure Storage to host a static website.

The goal was to understand how Azure Storage can serve website content, how files are organized within a Storage Account, and how changes to stored files affect a live website.

I also explored blob properties, configured a custom 404 error page, and verified that my updated website was accessible through its Primary Endpoint.

## Learning Objectives

- Create and configure an Azure Storage Account.
- Enable static website hosting.
- Understand the purpose of the `$web` container.
- Upload and update website files.
- Configure a custom error document.
- Review blob properties, including content type and access tier.
- Verify website functionality through the Primary Endpoint.

## Azure Services & Concepts

| Service / Concept | Purpose |
|---|---|
| Azure Storage Account | Provides the storage environment |
| Azure Blob Storage | Stores unstructured data as blobs |
| `$web` Container | Stores static website files |
| Static Website Hosting | Makes website content publicly accessible |
| Primary Endpoint | Provides the website's URL |

## Implementation

### 1. Storage Account Setup

Created an Azure Storage Account to provide the environment for hosting the website.

### 2. Static Website Configuration

Enabled the Static Website feature and configured the following documents:

- **Index document:** `index.html`
- **Error document:** `404.html`

Azure generated a Primary Endpoint for accessing the website.

### 3. Uploading Website Files

Uploaded the website files into the special `$web` container.

### 4. Updating Website Content

Modified the original `index.html` file

## What I Learned

This lab helped me understand how Azure Blob Storage can be used to host a static website and how the different storage components work together.

A few key things I learned:

- **Storage Accounts:** A Storage Account provides the overall environment for storing data and hosting services in Azure.
- **Containers:** Containers organize blobs within a Storage Account. The `$web` container is specifically used to store files for an Azure static website.
- **Blobs:** Individual files uploaded to a container are stored as blobs. In this lab, `index.html` and `404.html` were the blobs used for the website.
- **Static Website Hosting:** Azure can host static website files without requiring a traditional web server to manage.
- **Primary Endpoint:** Enabling static website hosting generates an endpoint that visitors can use to access the website.
- **Error Handling:** I learned how to configure a custom 404 page so visitors receive a helpful message when they try to access a page that doesn't exist.
- **Blob Properties:** I explored how properties such as Content Type (`text/html`) and Access Tier (`Hot`) describe how Azure stores and serves files.

### My Biggest Takeaway

I initially thought of the Storage Account, container, and blob as different settings within Azure. After working through the lab, I understand how they relate to one another.

I like to think of it as a filing cabinet: the Storage Account is the cabinet, the container is a drawer, and each blob is an individual file inside it.

This lab gave me practical experience navigating the Azure portal, configuring a storage service, deploying website files, and testing the results.

## 📸 Screenshots & Lab Evidence

The following screenshots document the Azure Static Website Hosting lab, from initial storage configuration to testing the deployed website.

---

### 01 | Storage Account

![Storage Account](./screenshots/01-storage-account.png)

### 02 | Web Container

![Web Container Files](./screenshots/02-web-container-files.png)

### 03 | Live Website — Version 2

![Version 2 Live](./screenshots/03-404-version-2-live.png)

### 04 | Custom 404 Page

![Custom 404 Page](./screenshots/04-05-custom-404.png)

### 05 | 404 Blob Properties

![404 Page Properties](./screenshots/05-404-properties.png)

### 06 | Index Blob Properties

![Index Page Properties](./screenshots/06-index-properties.png)

The container holds the HTML documents that Azure serves when someone visits the website.
