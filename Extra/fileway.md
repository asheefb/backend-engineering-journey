### 1. What is Flyway?

**Flyway is a database migration tool that manages database schema changes through version-controlled SQL scripts.**

### 2. How does Flyway work?

Flyway maintains SQL migration files inside your project.

Example:

```text
src/main/resources/
    db/
      migration/
        V1__create_login_users.sql
        V2__create_otp_verification.sql
        V3__create_departments.sql
        V4__create_jobs.sql
        V5__create_job_skills.sql
```

Each file represents a database change.

## 3. What happens when the application starts?

Suppose you start TalentFlow.

Flyway:

1. Checks the database.
2. Looks for a table called `flyway_schema_history`.
3. Checks which migrations have already executed.
4. Finds pending migration files.
5. Executes them in version order.
6. Records successfully executed migrations.

For example:

| Version | Migration | Status |
|---|---|---|
| V1 | Create login_users | Success |
| V2 | Create otp_verification | Success |
| V3 | Create departments | Success |
| V4 | Create jobs | Success |

On the next application startup, Flyway won't execute these migrations again.

## 5. Flyway vs MySQL Workbench

| MySQL Workbench | Flyway |
|---|---|
| Visual database management | Database migration management |
| Manually execute SQL | Automatically executes pending migrations |
| Inspect tables and relationships | Tracks schema changes |
| Useful for debugging | Useful for development and deployment |
| Doesn't inherently version-control schema changes | Version-controls migrations through SQL files |

They complement each other.

## 6. Why are we using Flyway in TalentFlow?

Imagine you deploy TalentFlow to AWS.

Later, you add a new feature requiring two additional database columns.

Without a migration tool, you might manually update the production database.

With Flyway:

1. Create a new migration SQL file.
2. Push it to GitHub.
3. Deploy the application.
4. Flyway executes the pending migration.

Your database schema stays synchronized with your application version.

---

### Remember this for interviews

**Question: What is database migration?**

Database migration is the process of managing and applying database schema changes in a controlled, versioned and repeatable manner.

**Question: Why Flyway?**

Flyway helps maintain database schema consistency across development, testing and production environments by executing version-controlled migration scripts.

---

### For TalentFlow

We'll introduce Flyway before creating our first new module's tables.

One thing to remember: Your existing Auth tables were created already. We need to baseline or otherwise account for that existing schema before enabling Flyway, rather than blindly running migrations that recreate those tables.

We'll handle that carefully when we configure it. 💪