
## 1. Create a New User
Run the following command (make sure to use your tenant's verified domain name, such as `@yourdomain.onmicrosoft.com`):

```bash
az ad user create \
  --display-name "Jane Doe" \
  --user-principal-name "jane.doe@yourdomain.onmicrosoft.com" \
  --password "TempPassword123!" \
  --force-change-password-next-sign-in true

```


---

## 2. Alternative: Invite Souvik's Existing Email Instead

If Souvik already has an email address (like `souvik@gmail.com` or `souvik@kemjethimalog.com`), you don't even need to create an `.onmicrosoft.com` login for him. You can **invite him as a Guest user** using his real email:

1. In the Azure Portal, search for **Microsoft Entra ID** in the top search bar.
2. Go to **Users** > **+ New user** > **Invite external user**.
3. Enter `souvik@kemjethimalog.com` (or his personal email) and click **Review + invite**.
4. Once invited, you can immediately assign him the `Reader` or `Contributor` role on `rg-kemjet-ilp-prod` using his real email address:
```bash
az role assignment create \
  --assignee "souvik@kemjethimalog.com" \
  --role "Owner" \
  --scope "/subscriptions/9f3615d8-cc44-4c01-b78b-df68d70ba1ac/resourceGroups/rg-kemjet-ilp-prod"

```