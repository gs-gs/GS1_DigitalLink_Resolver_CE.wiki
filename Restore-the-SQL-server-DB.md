# Introduction
The restoring SQL server database is a process of copying the snapshot of the stable database and restoring it to the new database. The restoring process will create a new database then delete the old database, it will take around 20 minutes to complete the process.
# Prerequisites
- Pulumi CLI installed version v3.86.0 or later.
- An AWS account with the necessary permissions and set up credentials for use with Pulumi.
- Docker machine installed and started on Mac.
# Restore SQL Server Database

1. Check out the branch:
    ```bash
    # Clone the repository (If you have not cloned the repository yet)
    git clone git@github.com:gs-gs/GS1_DigitalLink_Resolver_CE.git
    # Navigate to the repository
    cd GS1_DigitalLink_Resolver_CE
    # Checkout the branch
    git switch deploy
    git pull origin deploy
    ```

2. Setup environment variables:
- Copy the example environment variables file and update the values.
    ```bash
    cp ./infrastructure/.env.example ./infrastructure/.env
    ```
- Replace the value from https://github.com/gs-gs/fa-ag-trace/wiki/DLR's-variables.
- Update the DB_INSTANCE_IDENTIFIER with the current time that will trigger the restore process. For example, `DB_INSTANCE_IDENTIFIER=agtrace-sql-server-27-03-2024-14-27`.

3. Run the Pulumi program:
    ```bash
    # Navigate to the infrastructure directory
    cd infrastructure
    # Select the farm stack, that is the stack keeping the database instance
    pulumi stack select farm
    # Preview the changes
    pulumi preview
    # Deploy the changes
    pulumi up
    ```
    **NOTE**: The changes should **ONLY** affect the database instance and the route53 record.

![image](https://github.com/gs-gs/GS1_DigitalLink_Resolver_CE/assets/13606809/c2ad2a66-29e0-4bb5-8fb8-4499ba7c9858)

Then wait for the process to complete.


