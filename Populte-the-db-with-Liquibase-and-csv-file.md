## Populating the Database with CSV Files

This guide explains how to use Liquibase to populate the database with initial "seed" data from CSV files. This method is highly recommended for managing large amounts of data, as it keeps your data separate from your schema logic and is much cleaner than writing hundreds of individual SQL `INSERT` statements.

The process involves two main parts: creating the data files and creating a Liquibase changeset to load them.

-----

### Why Use CSV for Seeding? 🧑‍🌾

  * **Clarity**: Data is stored in a simple, readable, tabular format.
  * **Scalability**: It's easy to add, view, or bulk-edit hundreds of rows in a spreadsheet application.
  * **Separation**: It keeps your seed data neatly separated from your database migration logic (like creating tables).

-----

### How to Populate the Database with CSVs

#### Step 1: Create Your CSV Data Files

You'll need one CSV file for each table you want to populate. These files should be placed in a dedicated directory, for example, `src/main/resources/db/changelog/data/`.

**Key Rule**: The first row of each CSV file **must** be a header that contains the exact column names from your database table.

**Example: `members.csv`**
This file populates the `member` table.

```csv
# src/main/resources/db/changelog/data/members.csv
name,email,password,role
"Admin User","admin@herobeans.com","$2a$10$y3rEiacoc/0F1Qh0mVweo.rYAAuyCbOGhuPI/fk3XnC20irt21.nm","ADMIN"
"John Coffee","john@example.com","$2a$10$y3rEiacoc/0F1Qh0mVweo.rYAAuyCbOGhuPI/fk3XnC20irt21.nm","USER"
```

**Example: `coffees.csv`**
This file populates the `coffee` table. Note that columns like `created_at` are omitted because the database handles them automatically.

```csv
# src/main/resources/db/changelog/data/coffees.csv
name,body,sweetness,acidity,taste,brew_recommendation,origin,processing_method,roast_level,description,image_url
"Ethiopian Yirgacheffe","MEDIUM","HIGH","HIGHEST","Floral, citrus, and bright tea-like finish","FILTER","ETHIOPIA","WASHED_PROCESS","LIGHT_ROAST","A stunning single-origin coffee...","https://example.com/images/ethiopian-yirgacheffe.jpg"
"Colombian Huila Supremo","HIGH","MEDIUM","MEDIUM","Chocolate, caramel, nutty undertones","ESPRESSO","COLOMBIA","WASHED_PROCESS","MEDIUM_ROAST","Classic Colombian profile...","https://example.com/images/colombian-huila.jpg"
...
```

**Example: `package_options.csv`**
This file populates the `package_option` table, using `coffee_id` to link to the `coffee` table. The IDs `1`, `2`, etc., correspond to the order of rows in `coffees.csv`.

```csv
# src/main/resources/db/changelog/data/package_options.csv
coffee_id,weight,quantity,price
1,0,45,18.90
1,1,32,35.80
2,0,38,16.50
2,1,25,31.00
...
```

#### Step 2: Create the Liquibase Changeset

Next, create a new Liquibase changelog file (e.g., `002-seed-initial-data.yaml`) in your `src/main/resources/db/changelog/changes/` directory. This file will contain instructions to load your CSV files.

You will use the `loadData` command for each file. It's important to load the files in the correct order to respect foreign key constraints (load coffees before their package options).

```yaml
# src/main/resources/db/changelog/changes/002-seed-initial-data.yaml
databaseChangeLog:
  - changeSet:
      id: 3 # Use a new, unique ID
      author: Vittorio
      comment: "Load initial member data from CSV"
      changes:
        - loadData:
            tableName: member
            file: db/changelog/data/members.csv
            separator: ","
            quotchar: '"'
            encoding: UTF-8

  - changeSet:
      id: 4 # New unique ID
      author: Vittorio
      comment: "Load initial coffee data from CSV"
      changes:
        - loadData:
            tableName: coffee
            file: db/changelog/data/coffees.csv
            separator: ","
            quotchar: '"'
            encoding: UTF-8

  - changeSet:
      id: 5 # New unique ID
      author: Vittorio
      comment: "Load initial package option data from CSV"
      changes:
        - loadData:
            tableName: package_option
            file: db/changelog/data/package_options.csv
            separator: ","
            quotchar: '"'
            encoding: UTF-8
```

#### Step 3: Run the Application

Now, simply start your Spring Boot application. If your master changelog is configured to automatically include all files from the `changes` directory, Liquibase will detect this new file, execute the `loadData` commands, and populate your database with all the data from your CSVs.