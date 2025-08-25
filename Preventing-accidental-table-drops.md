Liquibase by nature helps us preventing accidental table drops.

1. Liquibase's most destructive command, `dropAll`, is designed with a safety feature. To execute it, you must explicitly add a `--force` flag. This prevents you from accidentally running it. You should **never use this command in a production environment as part of an automated script**.

2. Instead, you must explicitly create a dropTable **changeset** in a new **changelog** file. This means the action is intentional and visible in your Git history. It has an id and an author, so you can trace back changes.

In addition, we have created two users inside our database (excluding the superuser), specified in the `application-prod.properties`
- `liquibase_user`
   - High-privilege user.
   - Used only for schema migrations (e.g., creating or dropping tables).
   - Not used by the application at runtime.
- `app_user`
   - Low-privilege user.
   - Used by the application for normal operations (read/write).
   - Cannot drop or alter schema.

<img width="584" height="121" alt="Screenshot 2025-08-25 at 15 23 19" src="https://github.com/user-attachments/assets/e9c33acd-2e22-4460-8903-95a1e2a1a37d" />
<img width="673" height="137" alt="Screenshot 2025-08-25 at 14 54 43" src="https://github.com/user-attachments/assets/75186a43-4546-4193-90f6-20761ec8aac4" />
