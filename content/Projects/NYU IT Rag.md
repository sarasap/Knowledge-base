
1. Stored procedures as source of truth
2. Manually split stored procedures

Because the stored procedures had multiple temp tables and complex logic, you manually split each procedure into logical transformation sections.

But since the end users were business analysts, you did **not** expose every step.

You used the split procedure to derive only:
table-level lineage  
end-to-end column lineage
3. Create curated lineage input

For each final table, you created structured lineage metadata.
procedure_name  
target_table  
source_tables  
intermediate_objects  
business_description
For each final target column, you captured:
target_column  
source_objects  
intermediate_objects  
transformation_logic  
business_description

4.  Generate table-level chunks

For every final target table, you created one `TABLE_LEVEL` chunk.

This chunk answered questions like:

```
What source tables feed this target table? 
Which procedure loads this table?
What does this reporting table represent?
```

5. Generate end-to-end path chunks

For every final column in the target table, you created one `END_TO_END_PATH` chunk.

This chunk answered questions like:

```
Where does this column come from?
How is this column derived?
What transformation logic is applied?
```

6.  Insert chunks into `LINEAGE_CHUNKS`

You inserted all generated chunks into a Snowflake table.
7. Generate embeddings using Snowflake Cortex

After inserting the chunks, you generated vector embeddings for each `CHUNK_TEXT`.

You used:

```
AI_EMBED('snowflake-arctic-embed-l-v2.0', CHUNK_TEXT)
```


8. Build Streamlit application
9. User question is processed
10. Embed the user question
11.  Retrieve relevant chunks

The backend searched `LINEAGE_CHUNKS`



Table chunk:
CHUNK_TYPE:
TABLE_LEVEL

PROCEDURE_NAME:
LOAD_STUDENT_ENROLLMENT

TARGET_TABLE:
ANALYTICS.STUDENT_ENROLLMENT

TARGET_COLUMN:
NULL

SOURCE_TABLES:
["RAW.STUDENTS", "RAW.REGISTRATION"]

INTERMEDIATE_OBJECTS:
["TMP_STUDENT_BASE", "TMP_STUDENT_STATUS"]

CHUNK_TEXT:
Table ANALYTICS.STUDENT_ENROLLMENT is loaded by procedure LOAD_STUDENT_ENROLLMENT. It is built from RAW.STUDENTS and RAW.REGISTRATION. The procedure combines student profile data with registration data to produce enrollment reporting fields such as STUDENT_ID, PROGRAM_CODE, and STUDENT_STATUS.

CHUNK_TYPE:
END_TO_END_PATH

PROCEDURE_NAME:
LOAD_STUDENT_ENROLLMENT

TARGET_TABLE:
ANALYTICS.STUDENT_ENROLLMENT

TARGET_COLUMN:
STUDENT_STATUS

SOURCE_TABLES:
["RAW.REGISTRATION"]

SOURCE_OBJECTS:
["RAW.REGISTRATION.END_DATE"]

INTERMEDIATE_OBJECTS:
["TMP_STUDENT_STATUS.STUDENT_STATUS"]

TRANSFORMATION_LOGIC:
CASE WHEN END_DATE IS NULL THEN 'ACTIVE' ELSE 'INACTIVE' END

CHUNK_TEXT:
Column ANALYTICS.STUDENT_ENROLLMENT.STUDENT_STATUS is derived from RAW.REGISTRATION.END_DATE. The value is created using business logic that marks the student as ACTIVE when END_DATE is null and INACTIVE otherwise. The result flows through TMP_STUDENT_STATUS before being loaded into the final reporting table.


1. What source tables feed this reporting table?  
2. Where does this final column come from?  
3. How is this final column calculated?  
4. What business logic affects this metric/field?


You are a data lineage extractor. Given a Snowflake stored procedure, 
extract lineage as JSON records. Do not infer or guess. If something is 
not explicit in the SQL, omit it.

Produce two kinds of records:

TABLE_LEVEL (one per target table):
- chunk_type: "TABLE_LEVEL"
- procedure_name
- target_table (fully qualified)
- source_tables (array, only tables actually read)
- intermediate_objects (array of temp/staging objects)
- chunk_text: 2-4 sentences naming the target table, the procedure, 
  the source tables, and what the procedure does at a high level. 
  Include the literal table names.

COLUMN_LEVEL (one per column in the target table):
- chunk_type: "COLUMN_LEVEL"
- procedure_name
- target_table
- target_column
- source_columns (array of "TABLE.COLUMN" that feed this column)
- chunk_text: describe how this column is derived. State the source 
  column(s) and the transformation (join, CASE, aggregation, cast, 
  direct copy). Include the literal target_table and target_column 
  names. If it is a direct copy, say so. If the logic is unclear from 
  the SQL, write "Logic could not be determined from the procedure."

Rules:
- Use exact identifiers from the SQL. Do not invent column or table names.
- Trace through temp tables to the real source where the SQL makes it 
  traceable; otherwise name the temp object as the source.
- Output only a JSON array. No prose outside it.
