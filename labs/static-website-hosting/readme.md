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

The container holds the HTML documents that Azure serves when someone visits the website.

### 4. Updating Website Content

Modified the original `index.html` file
