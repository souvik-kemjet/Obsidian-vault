
### **Command to list all Recourse Group:**
```bash
az group list --output table
```

### **Command to list all Recourse Group:** Filter by location or tag
```bash
az group list --query "[?location=='eastus']" --output table az group list --tag Environment=Production --output table
```

### **Create New Resource Group**
```bash
az group create --name <ResourceGroupName> --location <Location>
```


---
## Recommended Production Setup Steps

1. **Tagging (Cost & Ownership)**  
    Add metadata tags now so every future cost report and audit log clearly identifies the environment and owner:
    ```bash
    az group update --name rg-kemjet-ilp-prod --tags Environment=Production Project=Kemjet-ILP
    ```

2. **Delete Lock (Accident Prevention)**  
Add a `CanNotDelete` lock so no one can accidentally wipe out the entire group. Note that users can still modify or add resources inside it:
```bash
az lock create --name PreventProdDelete --resource-group rg-kemjet-ilp-prod --lock-type CanNotDelete

```

3. **Role-Based Access Control (RBAC)**:
If a team works in this subscription, restrict who has `Contributor` or `Owner` rights on this specific group so developers only get `Reader` access in production:
```bash
az role assignment create --assignee <user-or-group-object-id> --role "Reader" --resource-group rg-kemjet-ilp-prod

```

4. **Budget Alerts (Optional)**:
    If you want to prevent unexpected cloud bills, set up a monthly cost alert scoped directly to `rg-kemjet-ilp-prod` in the Azure Portal under **Cost Management + Billing > Budgets**.



---

### **Find the actual PostgreSQL server name**
```
az postgres flexible-server list \
  --resource-group rg-kemjet-ilp-prod \
  --output table
```


### **Find your Container Apps**
```bash
az containerapp list \
  --output table
```

### **Find your Container Registry**
```bash
az acr list \
  --output table
```

### **Check the image currently running in DEV**
```bash
az containerapp show \
  --name YOUR_DEV_CONTAINER_APP \
  --resource-group YOUR_DEV_RESOURCE_GROUP \
  --query "properties.template.containers[].image" \
  --output table
```

### **Find the image digest**
```bash
az acr repository list \
  --name YOUR_ACR_NAME \
  --output table
```
Then inspect the relevant image:
```bash
az acr repository show-manifests \
  --name YOUR_ACR_NAME \
  --repository YOUR_BACKEND_IMAGE \
  --output table
```


### **Deploy the same image to your PROD Container App**
```bash
az containerapp update \
  --name ca-ilp-api-prod \
  --resource-group rg-kemjet-ilp-prod \
  --image YOUR_ACR.azurecr.io/YOUR_IMAGE@sha256:YOUR_DIGEST
```

