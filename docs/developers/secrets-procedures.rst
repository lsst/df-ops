##############################
Secrets Management Procedures
##############################

Intended audience: Anyone who is developing applications at the USDF.

Requesting Vault Access
=======================

To request access to Vault submit a `Service Now Ticket <https://slacprod.servicenowservices.com/gethelp.do>`__ and specify the Vault secrets path.  If you do not know the secret path ask a colleague who has access or if not known include the application name.
Say whether you need to read the secrets or also change them.

Logging In
==========

Run these on a USDF interactive node.  Replace ``<username>`` with your SLAC username and log in with your SLAC Windows password.

.. rst-class:: technote-wide-content

.. code-block:: bash

    module load vault
    export VAULT_ADDR=https://vault
    vault login -method=ldap username=<username>

The login token is written to ``~/.vault-token`` in your home directory and is valid for 8 hours.
Your home directory is on shared storage, so run ``vault token revoke -self`` when you are done.

Vault Path Layout
=================

Rubin secrets are in the KV version 2 mount ``secret`` under ``rubin/``.
An entry such as ``rubin/<environment>/<application>`` holds one or more fields, for example ``username`` and ``password``.
Applications deployed with Phalanx read from ``secret/rubin/<environment>/<application>``, where the environment prefix is set by ``vaultPathPrefix`` in the Phalanx environment file, for example ``secret/rubin/usdf-rsp`` for ``usdfprod``.

The same credential is often stored under more than one path (dev, int and prod, or several applications sharing one account).
When you change a credential, update every copy.

In the commands below, ``<path>`` is the path below the mount, for example ``rubin/<environment>/<application>``.

Listing Secrets
===============

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv list -mount=secret rubin
    vault kv list -mount=secret rubin/<environment>

Names ending in ``/`` are folders.  List them again to see what is inside.

Checking What You Can Do
========================

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault token capabilities secret/data/<path>

This command needs the full path with ``secret/data/`` in front.
``read`` means you can read the entry, ``create`` and ``update`` mean you can add or change it, and ``deny`` means you have no access.
If you need more, request it as described in `Requesting Vault Access`_.

Reading Secrets
===============

Show only the field names, without values:

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv get -mount=secret -format=json <path> | jq '.data.data | keys'

Show every field and its value:

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv get -mount=secret <path>

Show one value, for example a password:

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv get -mount=secret -field=<field> <path>

Values are printed in plain text.  Do not paste them into Slack, tickets or files.

Show when an entry was last changed and its current version:

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv metadata get -mount=secret <path>

Entering a Value Safely
=======================

Do not type a password on the command line as ``field=value``.  It is saved in your shell history.
Instead read it into a variable without echoing it, and pass it to Vault on standard input with ``field=-``:

.. rst-class:: technote-wide-content

.. code-block:: bash

    read -rs PW
    printf '%s' "$PW" | vault kv patch -mount=secret <path> <field>=-
    unset PW

``read -rs`` waits for you to paste the value and press Enter, and does not show it on screen.
Only one field per command can be read from standard input, so run this once per secret value.
Non-secret fields such as usernames can be given directly, for example ``username=reader``.

To store the contents of a file, such as an ``aws-credentials.ini`` with several profiles, use ``field=@file``:

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv patch -mount=secret <path> aws-credentials.ini=@/path/to/aws-credentials.ini

Delete the local file once it is in Vault.

Adding a New Secret
===================

Check first that the path is not already in use with ``vault kv list``.
Create the entry with ``vault kv put`` and its non-secret fields, then add each secret value as described in `Entering a Value Safely`_:

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv put -mount=secret <path> username=<username>
    read -rs PW
    printf '%s' "$PW" | vault kv patch -mount=secret <path> password=-
    unset PW

Use ``vault kv put`` only for a new entry.  On an existing entry it removes every field you do not list.

Updating an Existing Secret
===========================

Use ``vault kv patch`` to change one field.  The other fields stay as they are.

.. rst-class:: technote-wide-content

.. code-block:: bash

    read -rs PW
    printf '%s' "$PW" | vault kv patch -mount=secret <path> password=-
    unset PW

``vault kv patch`` also adds a field that does not exist yet:

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv patch -mount=secret <path> username3=<username>

Confirm the change: ``current_version`` from ``vault kv metadata get`` goes up by one for each patch.

If a field holds a whole file, patching it replaces the whole file, including every profile or entry in it.

Vault stores the credential but does not issue it.
Change the credential at its source first, then update Vault: S3 keys come from the S3DF storage team, database passwords from the database administrator, and application-internal keys from the application owner.
If you change a password yourself, for example on a database role you own, update Vault right away so the two do not drift apart.

Undoing a Change
================

Vault keeps earlier versions of each entry.

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv get -mount=secret -version=<n> <path>
    vault kv rollback -mount=secret -version=<n> <path>

``rollback`` writes the old version back as a new version.

Deleting a Secret
=================

.. rst-class:: technote-wide-content

.. code-block:: bash

    vault kv delete -mount=secret <path>

This hides the latest version, and ``vault kv undelete`` can bring it back.
``vault kv metadata delete`` removes the entry and all its versions for good.

Deleting an entry in Vault does not disable the credential.  Ask its owner to disable it at the source.

Using Vault Secrets in Kubernetes
=================================

Applications must not read secrets from files in home directories or from Vault at run time.
Instead, the Vault Secrets Operator in each vCluster copies Vault secrets into Kubernetes Secrets, and pods read them as environment variables or mounted files.

For a Phalanx application:

#. List each secret the application needs in ``applications/<application>/secrets.yaml``.
#. Add a ``VaultSecret`` template that points at the application's Vault path:

   .. rst-class:: technote-wide-content

   .. code-block:: yaml

       apiVersion: ricoberger.de/v1alpha1
       kind: VaultSecret
       metadata:
         name: "<application>"
       spec:
         path: "{{ .Values.global.vaultSecretsPath }}/<application>"
         type: Opaque

   The operator creates a Kubernetes Secret with the same name, and one key for each field in Vault.
#. Reference the keys from the pod with ``secretKeyRef`` (for environment variables) or a ``secret`` volume (for files such as ``aws-credentials.ini`` or a PostgreSQL password file).
#. Store the values in Vault as described in `Adding a New Secret`_.

The ``ephemcache`` application in Phalanx is a complete example: a CronJob that reads its PostgreSQL user and password from Vault.

A changed Kubernetes Secret does not restart running pods.
After updating Vault, restart long-running workloads:

.. rst-class:: technote-wide-content

.. code-block:: bash

    kubectl rollout restart deployment/<deployment> -n <namespace>

A CronJob starts a new pod on each run, so it uses the new value from its next run onward.

Secrets for Scheduled Jobs
==========================

Jobs that run on a schedule and need credentials, such as a cron entry on ``sdfcron001`` that submits a Slurm job, should not keep passwords or keys in files under ``~/.lsst`` or other home directories.
There is currently no supported way for a Slurm job to log in to Vault without a person present.

Run these jobs as a Kubernetes CronJob in a Phalanx application instead, with credentials delivered as described in `Using Vault Secrets in Kubernetes`_.
A CronJob can mount ``/sdf`` storage through a PersistentVolumeClaim and run as your own UID so that file permissions work as they do today.
See the ``ephemcache`` application in Phalanx for an example.

Rotating a Credential
=====================

#. Get the new credential from its owner.
#. Find every Vault path that holds the old value.
#. Update every copy as described in `Updating an Existing Secret`_.
#. Confirm the Kubernetes Secret has changed, then restart every workload that uses it.
#. Check that the application works with the new credential.
#. Ask the owner to disable the old credential.

Vault keeps old versions of a secret, so a rotated credential is only safe once the old one has been disabled at its source.
