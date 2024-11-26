1. **Install GLUE Software Framework**  If you haven't installed GLUE yet, follow the native installation instructions in the **<a href="https://github.com/giffordlabcvr/gluetools/wiki" target="_blank">GLUE User Guide</a>**.

2. **Download the CHIKV-GLUE Repository** Clone or download the CHIKV-GLUE repository.

3. **Load the Prebuilt Database** A prebuilt version of the CHIKV-GLUE database is available in the repository, so you don’t need to build it locally. To load this database into your local MySQL system, use the following commands, adjusting to match your MySQL installation:

```
   gunzip chikv_glue.sql.gz
   
   /usr/local/mysql/bin/mysql  --user=gluetools --password=glue12345 GLUE_TOOLS < chikv_glue.sql
```

Once you have done this, start the GLUE **[command line interpreter](https://github.com/giffordlabcvr/CHIKV-GLUE/wiki/Navigating-and-Querying)** and check to see if the project is there.

```
Mode path: /
GLUE> list project 
+==============+=========================================================+
|     name     |                       description                       |
+==============+=========================================================+
| chikv       | A GLUE project for chikungunya virus (CHIKV)             |
+==============+=========================================================+
Projects found: 1
Mode path: /
GLUE> 
```

Alternatively, if you prefer to build the project locally from scratch, follow these steps:

1. **Navigate to the CHIKV-GLUE Directory** 

2. **Start the GLUE Command-Line Interpreter** 

3. **Build the Core Project** To build the core project run the following command:

```
   Mode path: /
   GLUE> run file buildChikvProject.glue
```


* * * * *

