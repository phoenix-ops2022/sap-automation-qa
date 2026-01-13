# Telemetry Setup Guide

## Overview

This guide outlines the steps to create an Azure Data Explorer (Kusto) cluster and an Azure Log Analytics Workspace. It also covers the Azure roles required to ingest data into these resources.

## Azure Data Explorer (Kusto) Cluster Setup

1. **Log in to the Azure Portal:**  
   Navigate to [Azure Portal](https://portal.azure.com) and sign in with your Azure credentials.

2. **Create a Resource Group:**  
   - Click on "Resource groups" in the left navigation pane.  
   - Click "Add" and provide a name and region for your resource group.

3. **Create an Azure Data Explorer Cluster:**
   - In the Azure Portal, click "Create a resource" and search for "Azure Data Explorer Clusters."  
   - Click "Create."  
   - Fill in the required details:
     - **Subscription and Resource Group:** Select the subscription and resource group created earlier.
     - **Cluster Details:** Provide a unique cluster name and select a region.
     - **Pricing Tier:** Choose the pricing tier that meets your needs.
   - Click "Review + Create" and then "Create" to deploy the cluster.

4. **Create a Database in the Cluster:**
   - Once the cluster deployment is complete, navigate to the cluster resource.
   - Under the "Settings" section, select "Databases."
   - Click "Add database" and provide the database name and retention policies. Have this name handy as it will be one of the parameters for the telemetry setup.
   - Click "Apply" to create the database.

5. **Create a Table in the Database:**
   - In the Azure Data Explorer cluster resource, go to the database you created.
   - Click on Query and run the Kusto Query mentioned [here](../src/templates/telemetry_schema.kql) to create a table schema.

6. **Assign Azure Roles for Data Ingestion:**
   To assign a role:
   - Go to the Azure Data Explorer cluster resource.
   - Click on Permissions under Security and networking.
   - Click "Add" select the AllDatabasesAdmin, then add managed identity that you used to configure the deployer virtual machine.
   - Click "Save."

7. **Parameters**
    - **adx_cluster_fqdn:** Azure Data Explorer Cluster FQDN [Data Ingestion URI].
    - **adx_database_name:** Azure Data Explorer Database Name [Database Name]
    - **adx_client_id:** Azure Data Explorer Client ID [MSI Client ID]
    - **telemetry_table_name:** Name of the table in the ADX database SAP_AUTOMATION_QA

## Azure Log Analytics Workspace Setup

1. **Log in to the Azure Portal:**  
   Login to [Azure Portal](https://portal.azure.com) with your credentials.

2. **Create a Resource Group (if needed):**  
   If you haven't already created a resource group for Log Analytics, follow the same step as above.

3. **Create a Log Analytics Workspace:**  
   - Click on "Create a resource" and search for "Log Analytics Workspace."  
   - Click "Create."  
   - Fill out the required details:
     - **Subscription and Resource Group:** Select the desired subscription and resource group.
     - **Name:** Provide a unique workspace name.
     - **Region:** Choose the region where the workspace will reside.
   - Click "Review + Create" and then "Create" to deploy the workspace.

4. **Assign Azure Roles for Data Ingestion:**  
   To ingest or work with data in a Log Analytics Workspace, assign the following roles:
   - **Log Analytics Contributor:** Grants permissions to submit and manage data in the workspace.

   To assign a role:
   - Navigate to the Log Analytics Workspace resource.
   - Click on "Access control (IAM)."  
   - Click "Add role assignment," choose the role (e.g., Log Analytics Contributor), then add managed identity, group, or service principal.
   - Click "Save."

5. **Parameters**
    - **laws_workspace_id:** Log Analytics Workspace ID [Workspace ID]
    - **laws_shared_key:** Log Analytics Shared Key [Primary Key]
    - **telemetry_table_name:** Name of the table in Log Analytics SAP_AUTOMATION_QA
## Azure Blob Storage Setup

1. **Log in to the Azure Portal:**  
   Navigate to [Azure Portal](https://portal.azure.com) and sign in with your Azure credentials.

2. **Create a Storage Account (if needed):**  
   - Click on "Create a resource" and search for "Storage account."
   - Click "Create."
   - Fill in the required details:
     - **Subscription and Resource Group:** Select the desired subscription and resource group.
     - **Storage account name:** Provide a unique storage account name (lowercase letters and numbers only).
     - **Region:** Choose the region where the storage account will reside.
     - **Performance:** Select Standard or Premium based on your needs.
     - **Redundancy:** Choose the redundancy option (LRS, GRS, etc.).
   - Click "Review + Create" and then "Create" to deploy the storage account.

3. **Create a Container:**
   - Once the storage account is deployed, navigate to the storage account resource.
   - Under "Data storage," click on "Containers."
   - Click "+ Container" and provide a container name (e.g., "sap-telemetry").
   - Set the public access level (typically "Private" for telemetry data).
   - Click "Create."

4. **Get the Connection String:**
   - In the storage account resource, go to "Access keys" under "Security + networking."
   - Copy either the "Connection string" from key1 or key2.
   - **For production use:** Store this connection string in Azure Key Vault (see step 5).

5. **Store Connection String in Azure Key Vault (Recommended for Production):**
   - Navigate to your Key Vault (e.g., "az-kv-sap-aid-eastus") in the Azure Portal.
   - Go to "Secrets" under "Objects."
   - Click "+ Generate/Import."
   - Name: "blob-connection-string" (or your preferred name).
   - Value: Paste the connection string from step 4.
   - Click "Create."
   - After creation, click on the secret, then the current version.
   - Copy the "Secret Identifier" - this is your `blob_storage_key_vault_secret_id`.
   - Format: `https://<vault-name>.vault.azure.net/secrets/<secret-name>/<version>`

6. **Assign Azure Roles for Key Vault Access:**
   The managed identity needs permission to read secrets from Key Vault:
   - Navigate to your Key Vault in the Azure Portal.
   - Click on "Access control (IAM)."
   - Click "Add role assignment."
   - Select the "Key Vault Secrets User" role.
   - For "Assign access to", choose "Managed identity."
   - Click "+ Select members", choose your subscription.
   - Under "Managed identity", select your user-assigned or system-assigned identity.
   - Click "Review + assign."

7. **Parameters**
   
   **Option 1: Direct Connection String (Not Recommended for Production)**
   - **blob_storage_connection_string:** Azure Blob Storage Connection String [Access Keys > Connection string]
   - **blob_storage_container_name:** Container name (e.g., "sap-telemetry")
   
   **Option 2: Key Vault Secret (Recommended for Production)**
   - **blob_storage_key_vault_secret_id:** Secret Identifier from Key Vault
   - **blob_storage_container_name:** Container name (e.g., "sap-telemetry")
   - **msi_client_id:** (Optional) Managed Identity Client ID - leave empty for system-assigned identity