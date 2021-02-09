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