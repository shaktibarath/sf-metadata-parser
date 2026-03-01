# Sample Usage — SF Metadata Parser Skill

## Example Prompts

Here are some prompts you can use with Claude after installing this skill:

### 1. Full Data Dictionary

```
I've uploaded my SuccessFactors $metadata XML file.
Please parse it and create an Excel data dictionary with:
- A summary sheet showing all entities grouped by module
- Individual sheets for the top Employee Central entities
- A flat "All Fields" sheet I can search through
- A navigation properties sheet showing entity relationships
```

### 2. Quick Entity Lookup

```
From the uploaded metadata, show me all fields on the EmpJob entity.
I need to know which fields are required, which are filterable,
and which are custom fields.
```

### 3. Instance Comparison

```
I've uploaded two metadata files — one from our DEV instance and one from PROD.
Compare them and tell me:
- Which entities exist in PROD but not DEV
- Which custom fields were added to PROD but haven't been transported to DEV
- Any differences in field properties (like a field being required in one but not the other)
```

### 4. Integration Mapping Sheet

```
Parse this metadata and create a CSV file with these columns:
Entity, Field Name, Label, Data Type, Max Length, Required, Creatable, Updatable

Only include entities that start with "Emp" or "Per" (Employee Central).
I need this for our payroll integration mapping.
```

### 5. Custom Field Audit

```
From this metadata, find all custom fields (fields starting with cust_).
Group them by entity and show me:
- How many custom fields each entity has
- The data types being used
- Which ones are required

Export to Excel with a summary chart.
```

### 6. API Planning

```
I'm building an integration that needs to create new hires via the SF API.
From this metadata, show me:
- All required fields on User, EmpEmployment, EmpJob, and PerPersonal
- Which fields are creatable
- The navigation path from User to each related entity
- Max lengths for all string fields (so I can validate input)
```

## Tips

- Upload the full `$metadata` XML file for best results (usually downloaded from `https://<your-instance>.successfactors.com/odata/v2/$metadata`)
- For instance comparison, name your files clearly (e.g., `metadata_dev.xml` and `metadata_prod.xml`)
- You can ask follow-up questions after the initial parse — Claude remembers the parsed structure
- Request specific output formats: "as Excel", "as CSV", "as a Word document"
