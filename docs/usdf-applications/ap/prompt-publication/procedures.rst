##########
Procedures
##########

Intended audience: Anyone who is administering the Prompt Publication Service.

Deployment
==========

Deployed via Phalanx.
Scheduled scale up and down daily via CronJobs.

Maintenance
===========

Database migrations
-------------------

`Alembic <https://alembic.sqlalchemy.org/>`_ is used to manage the database
schema for the Prompt Publication State Database.

To apply the latest database schema to the production database:

.. code-block:: shell

   git clone https://github.com/lsst-dm/prompt_publication_service.git
   cd prompt_publication_service
   uv run alembic -x 'database_url=postgresql://<username>@usdf-butler-prompt-publication-db-tx.sdf.slac.stanford.edu/promptpub' upgrade head

The database schema used by the service is defined in
`schema.py <https://github.com/lsst-dm/prompt_publication_service/blob/main/src/prompt_publication_service/schema.py>`_.
To modify the database schema, first update the SQLAlchemy models in ``schema.py``.
Then generate a new migration file using Alembic:

.. code-block:: shell

   uv run alembic -x 'database_url=postgresql://<username>@usdf-butler-prompt-publication-db-tx.sdf.slac.stanford.edu/promptpub' revision --autogenerate -m "summary of migration"

You will likely need to review and modify the generated migration, unless the
changes are very simple.

Backup
======
.. Procedures for backup including how to verify backups.

Cold Startup
============
.. Steps if needed to recover application after downtime or disaster.

Set up prompt repo
------------------

1. Enable the AlloyDB cluster via Terraform by setting ``butler_prompt_data_products_enabled = true`` in
   ``idf_deploy/environment/deployments/science-platform/env/<env>-cloudsql.tfvars``.
   Open a Pull Request and ensure the Terraform Plan of the GitHub Actions is correct.
   Merging to ``main`` auto-applies via the corresponding GitHub Actions
   workflow and creates:

   - AlloyDB cluster ``butler-prompt-<env>``
   - Primary instance ``butler-prompt-<env>-primary`` (public IP enabled)
   - Read pool instance ``butler-prompt-<env>-readpool`` (private IP only)
   - Private DNS record ``alloydb-butler-prompt.rsp-sql-<env>.internal`` pointing
     at the read pool IP
   - Service account ``usdf-alloydb-auth-proxy`` with ``roles/alloydb.client``

2. Obtain postgres admin access, via GCP console or via ``gcloud`` commands.

3. Create the database ``prompt`` and required extension ``btree_gist``.
   One way to do it is via AlloyDB Studio.
   In AlloyDB Studio, connect as ``postgres`` and run:

   .. code-block:: sql

      CREATE DATABASE prompt;

   Switch the database ``prompt``, then:

   .. code-block:: sql

      CREATE EXTENSION btree_gist;

4. Create postgres user ``prompt_pub`` and grant it privileges to the ``prompt`` database.

5. Verify connection from SLAC via the `AlloyDB Auth Proxy <https://docs.cloud.google.com/alloydb/docs/auth-proxy/connect>`_.
   Generate a key for the ``usdf-alloydb-auth-proxy`` service account, then:

   .. code-block:: shell

      alloydb-auth-proxy \
        --credentials-file=<key.json> --public-ip \
        --address=127.0.0.1 --port=5432 \
        "projects/<project-id>/locations/us-central1/clusters/butler-prompt-<env>/instances/butler-prompt-<env>-primary"

   A key can be found at SLAC's vault:

   .. code-block:: shell

      vault kv get secret/rubin/<vCluster-name>/prompt-pub

   Then one way to test the connection is ``psql "host=127.0.0.1 port=5432 user=prompt_pub dbname=prompt"``.

6. Run ``lsst.prompt_publication_service.scripts.initialize_google_repo`` at the Google RSP to set up the ``prompt`` repo where datasets will be published at Google.

   .. code-block:: shell

       git checkout https://github.com/lsst-dm/prompt_publication_service.git
       cd prompt_publication_service
       # Set up the LSST stack.  (Note: uv does not work here, because the setup script needs packages only shipped as part of the stack.)
       setup lsst_distrib
       setup -k -r .

       python -m lsst.prompt_publication_service.scripts.initialize_google_repo dp2 postgresql://ALLOYDB_USERNAME@ALLOYDB_MASTER_IP:5432/prompt SCHEMA_NAME

Set up state database
----------------------

The Prompt Publication Service's state database is a separate Postgres database at USDF.
Its schema can created via Alembic migration.

1. Confirm the empty database is reachable directly:

   .. code-block:: shell

      psql "postgresql://<user>:<password>@<host>:<port>/<dbname>" -c "\dt"

   An empty result confirms no tables exist yet.

2. Check out `prompt_publication_service
   <https://github.com/lsst-dm/prompt_publication_service>`_ on ``main``.

3. Run the Alembic migration from the repository root (where ``alembic.ini`` lives), passing the state database URL via ``-x database_url=``:

   .. code-block:: shell

      PYTHONPATH=python uv run alembic -x database_url="postgresql://<user>:<password>@<host>:<port>/<dbname>" upgrade head

4. Verify the migration applied, either via Alembic:

   .. code-block:: shell

      PYTHONPATH=python uv run alembic -x database_url="postgresql://<user>:<password>@<host>:<port>/<dbname>" current

   which should report ``b59eced2ad76 (head)``, or directly in Postgres:

   .. code-block:: shell

      psql "postgresql://<user>:<password>@<host>:<port>/<dbname>" -c "SELECT * FROM alembic_version;"

   which should return one row with ``version_num`` of ``b59eced2ad76``.
   ``\dt`` should no longer be empty.

Cold Shutdown
=============
.. Any procedures needed to cleanly shutdown application before USDF downtime.

Reproduce Service
=================
.. How to reproduce service for testing purposes.
