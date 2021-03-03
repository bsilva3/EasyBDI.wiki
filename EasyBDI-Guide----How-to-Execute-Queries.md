# The user interface
Queries are created using the below graphical user interface
[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/query_ui_numbered.png|frame|alt=EasyBDI - Querying Interface]]

To create queries, drag columns from the star schema on the left and drop them on specific areas to create operations. The interface is composed by the following:
- 1 - Change star schema
- 2 - Elements from current star schema. Columns can be dragged to areas 3 through 8
- 3 - Rows Area. Columns placed here will have their values displayed in rows (equal to Select in SQL). Only dimensions can be dropped here
- 4 - Columns Area. Columns placed here will have their values displayed in columns (equal to pivot operation in SQL). Only dimensions can be dropped here, up to a maximum of 3 columns, or only 1 if a measure is present in area 5.
- 5 - Aggregations Area. Columns placed here will have their values displayed in rows and aggregate functions can be added on each dropped column (sum, avg, count). Measures and dimensions can be dropped here
- 6 - Rows Filter Area. Applies filters to the dropped attributes (which should be present in the rows area)
- 7 - Columns Filter Area. Applies filters to the dropped attributes (which should be present in the columns area)
- 8 - Aggregations Filters Area. Only columns from the Aggregate Area can be dragged and dropped here. Adds filters to the aggregations
- 9 - Results are here presented
- 10 - Controls to execute the query or clear fields

Elements in the rows, columns, and aggregations area are organized by tables.

Additional operations can be performed on EasyBDI:
- Ordering - by selecting and right-clicking an attribute in either the rows, columns, or aggregations area, it is possible to sort results in ascending or descending order
- Add count(\*) (only in the aggregations area) by right-clicking any attribute and selecting the "Count(\*)" Option
- Add distinct (only in the aggregations area) by right-clicking an attribute and selecting the "add/remove distinct" option. This "distinct" can be removed by selecting the same option
- Options to remove an attribute in any area, by selecting an attribute, right-clicking and select "Delete"
- Options to change to a manual edition mode on either the aggregations area or any filters area. This allows users to write aggregations, or filters, depending on the area using SQL syntax. Attributes must be referenced by their qualified name ("table.column") and SQL commands are not allowed, such as SELECT, FROM, etc... . This allows users to create more complex filters/aggregations that would not be possible with only the graphic interface

# Examples of queries
Below are some examples of queries that can be executed by EasyBDI.


[[https://github.com/bsilva3/EasyBDI/blob/master/easybdi_prints/minho/query_minho4.png|frame|alt=EasyBDI - Query Example with aggregations and filters]]

The resulting SQL query (which can be seen in the logs of EasyBDI by the user) is the following:
    SELECT SUM(lo.revenue), d.year, p.brand1 
    FROM lineorder lo JOIN date_dim d ON lo.orderdate = d.datekey 
    JOIN part p ON lo.partkey = p.partkey 
    JOIN supplier s ON lo.suppkey = s.suppkey 
    WHERE p.category = 'MFGR#12' and s.region = 'AMERICA' 
    GROUP BY d.year, p.brand1 
    ORDER BY d.year, p.brand1;

