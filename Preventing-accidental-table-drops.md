Liquibase by nature helps us preventing accidental table drops.

1. Liquibase's most destructive command, `dropAll`, is designed with a safety feature. To execute it, you must explicitly add a `--force` flag. This prevents you from accidentally running it. You should **never use this command in a production environment as part of an automated script**.

2. Instead, you must explicitly create a dropTable **changeset** in a new **changelog** file. This means the action is intentional and visible in your Git history. It has an id and an author, so you can trace back changes.

In addition, we have created a `liquibase_user` inside our database, specified in the `application-prod.properties` without the DROP permission.
<img width="564" height="63" alt="Screenshot 2025-08-26 at 17 01 23" src="https://github.com/user-attachments/assets/f86d12c1-5459-4c71-81f1-481a3e4aba70" />
