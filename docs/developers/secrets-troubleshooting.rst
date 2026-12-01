###################################
Secrets Management Troubleshooting
###################################

Intended audience: Anyone who is developing applications at the USDF.

Vault Secret Not Updating in Kubernetes
=======================================

**Symptoms:**
The secret was updated in Vault, but the application still uses the old value or fails to authenticate.

**Cause:**
Either the Vault Secrets Operator has not copied the new value into the Kubernetes Secret yet, or the Kubernetes Secret was updated but the pods were started before the change.
Kubernetes does not restart pods when a Secret changes.

**Solution:**

#. Confirm the Vault change with ``vault kv metadata get -mount=secret <path>`` and check ``updated_time``.
#. Check the Kubernetes Secret's last update and the ``VaultSecret`` status:

   .. rst-class:: technote-wide-content

   .. code-block:: bash

       kubectl get vaultsecret <name> -n <namespace> -o yaml
       kubectl get secret <name> -n <namespace> -o jsonpath='{.metadata.managedFields[*].time}'

#. If the ``VaultSecret`` status shows an error, check the operator logs in the ``vault-secrets-operator`` namespace.
   A common cause is that the operator cannot read the path, or does not trust the Vault server certificate.
#. Once the Kubernetes Secret has the new value, restart the workload with ``kubectl rollout restart deployment/<deployment> -n <namespace>``.
   CronJobs pick up the new value on their next run.
