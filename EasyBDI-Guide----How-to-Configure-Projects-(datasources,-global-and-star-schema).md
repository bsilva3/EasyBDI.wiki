## Starting with EasyBDI
The first time EasyBDI is executed, it is necessary to select the Trino directory, which can be done from the graphic interface on the main screen by selecting the "Change Presto Directory".

[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/main_menu.png|frame|alt=EasyBDI - Main Menu]]

# Creating a new project
Select the "Create New Project". This will show a prompt to name the new project. After this, a new screen is shown. This is the first of 4 screens that act as a wizard for the entire configuration process

## Adding Data Sources

Data sources can be added by selecting their model, URL, and credentials if needed. <br>
Note that, in some data sources where a database needs to be specified in the URL (such as PostgreSQL), the name field will be hidden and the user only needs to insert the URL of the database to access the server.<br>
After writing all details, click the "Add Data Source" button, and it will appear on the list.

[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/config_datasource.png|frame|alt=EasyBDI Project Configuration - Adding data sources]]

 Each data source of the list needs to have a connection test to check if Trino can connect to it. Select a data source and click "Test Selected DS Connection" to do so. The status of this test is presented on the list on the left. Every data source needs to have been successfully connected before proceeding.

## Filtering Elements
The next screen presents, for each data source, their schemas, and tables (or similar structure depending on the data source, but relational structures are adopted here). It is possible to uncheck certain data sources, schemas, or tables and EasyBDI will not consider them for the next step, which is to propose a global schema automatically.

[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/schema_selector_emp.png|frame|alt=EasyBDI Project Configuration - Filtering Data sources/schemas/tables]]

## Refining the Proposed Global Schema
EasyBDI's automatically proposed global schema is presented on the left side of the screen shown below, and the local schema is shown on the right. Both are organized by hierarchies.

[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/global_schema_ui_example.png|frame|alt=EasyBDI Project Configuration - Global schema Edition]]

### Validate Correspondences between schemas
The columns from tables in the global schema must have their correspondences on the local schema checked. If something is wrong, several operations are possible to correct the correspondences:
- If one column has an incorrect correspondence to a column in the local schema it is possible to delete said correspondence by selecting it, right-clicking and selecting the "Delete" option, then drag the correct column from the local schema and drop in either the global column node or the "Matches" node of the said global column
- If a global table has many errors (incorrect columns with bad correspondences), it is possible to delete the global table and drag a local table, and dropping it on the global schema area. This will create a new global table with the same organization as the local table with correspondences to that local table.
COMPLETAR...(criar colunas)?

### Other validations

The data type of the columns in the global schema can be changed if necessary. To do this, select a column, right-click, select the "Change data type" option and select the appropriate data type. It is the user's responsibility to change into a data type suitable for the data present in the column.

[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/change_datatype.png|frame|alt=EasyBDI Project Configuration - Global schema Edition]]

It is also important to validate key constraints, namely foreign key constraints, as they will be necessary for query generation in order to create joins between the fact and dimensions.
Primary key constraints can be added or removed in any column by right-clicking and selecting the "add/remove Primary key" option
Foreign keys can also be added or removed by selecting the "add/remove Foreign Key" option. If adding a foreign key, a window will open, prompting to select the table and the column (which must be a primary key) to be referred. At least one primary key must exist, so it is advised to first validate the primary keys.

## Star Schema Creation
The last step is to create a star schema by selecting the tables from the global schema that are dimensions and facts, as well as the measures in the facts table. Numeric attributes that are not foreign keys of the selected facts table are shown as possible measures, which can be checked or unchecked to mark them or not as measures.

[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/star_schema_creation.png|frame|alt=EasyBDI Project Configuration - Global schema Edition]]

# Edit Projects