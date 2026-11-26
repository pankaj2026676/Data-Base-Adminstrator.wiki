<img width="1286" height="722" alt="image" src="https://github.com/user-attachments/assets/e61c6de0-0070-4690-83b6-5670cf5e5d27" />

<html>
<body>
<!--StartFragment--><h2><strong>1. What is a Parameter File?</strong></h2><p>A Parameter File is used by Oracle Database during startup. It contains configuration parameters that tell Oracle how to start and configure the database.</p><p>For example:</p><ul><li><div><div><p>How much memory should Oracle allocate?</p></div></div></li><li><div><div><p>What should be the database name?</p></div></div></li><li><div><div><p>Where are the control files located?</p></div></div></li><li><div><div><p>What should be the database block size?</p></div></div></li><li><div><div><p>How many processes are allowed?</p></div></div></li></ul><p>Oracle has two types of parameter files:</p><div><div><div><p>1. SPFILE</p></div><p><span><strong>Server Parameter File</strong></span></p><ul><li><div><div><p>Binary file.</p></div></div></li><li><div><div><p>Dynamic parameter file.</p></div></div></li><li><div><div><p>Changes can be made using SQL commands.</p></div></div></li><li><div><div><p>Oracle can automatically save parameter changes.</p></div></div></li><li><div><div><p>Normally stored in <code>$ORACLE_HOME/dbs</code>.</p></div></div></li></ul></div><div></div><div><div><p>2. PFILE</p></div><p><span><strong>Parameter File (Initialization File)</strong></span></p><ul><li><div><div><p>Text file.</p></div></div></li><li><div><div><p>Static/manual parameter file.</p></div></div></li><li><div><div><p>Can be edited using a text editor like <code>vi</code>.</p></div></div></li><li><div><div><p>Changes generally require a database restart to take effect.</p></div></div></li><li><div><div><p>Normally stored in <code>$ORACLE_HOME/dbs</code>.</p></div></div></li></ul></div></div><h2><strong>2. Difference Between SPFILE and PFILE</strong></h2><div><div>
Feature | SPFILE | PFILE
-- | -- | --
Full form | Server Parameter File | Parameter File
Format | Binary | Text
Modification | SQL command | Manual editing
Type | Dynamic | Static/manual
Automatic changes | Yes | No
Extension | .ora | .ora

</div></div><p><span><strong>Important correction for your notes:</strong></span> The image mentions <code>sga_size</code> and <code>pga_size</code> as questions. Common Oracle 19c initialization parameter names are <code>sga_target</code> and <code>pga_aggregate_target</code>, not <code>sga_size</code> and <code>pga_size</code>.</p><p>Check parameters:</p><div><div><pre dir="ltr"><code>SHOW PARAMETER SGA;

SHOW PARAMETER PGA;

SHOW PARAMETER DB_NAME;

SHOW PARAMETER DB_BLOCK_SIZE;

SHOW PARAMETER CONTROL_FILES;

SHOW PARAMETER AUDIT_FILE_DEST;

SHOW PARAMETER UNDO_TABLESPACE;

SHOW PARAMETER PROCESSES;</code></pre></div></div><!--EndFragment-->
</body>
</html>

5. How to Check Whether Oracle Is Using SPFILE or PFILE
Connect to SQL*Plus:
sqlplus / as sysdba


Execute:
SHOW PARAMETER SPFILE;


Example output:
NAME        TYPE       VALUE
----------- ---------- ------------------------
spfile      string     /u01/.../dbs/spfileprod.ora


If the VALUE contains a file path, Oracle is using that SPFILE.

If the VALUE is blank, the database was started using a PFILE.
6. How to Create PFILE From SPFILE
This is one of the most important practical DBA commands.

Situation: You have an SPFILE and want to create a text-based backup of its parameters.

Step 1. Connect as SYSDBA.
sqlplus / as sysdba


Step 2. Check the current SPFILE.
SHOW PARAMETER SPFILE;


Step 3. Create PFILE from SPFILE.
CREATE PFILE FROM SPFILE;


Oracle creates a PFILE in the default location.

Step 4. Create PFILE at a specific location.
CREATE PFILE='/u02/initprod.ora' FROM SPFILE;


Here:
- /u02/ = Destination directory.
- initprod.ora = PFILE name.
- FROM SPFILE = Read parameters from SPFILE.
7. How to Create SPFILE From PFILE
Situation: You have a PFILE and want to create an SPFILE.

Step 1. Connect as SYSDBA.
sqlplus / as sysdba


Step 2. Create SPFILE from PFILE.
CREATE SPFILE FROM PFILE;


Step 3. Create SPFILE at a specific location.
CREATE SPFILE='/u02/spfileprod.ora'
FROM PFILE='/u02/initprod.ora';


This creates a binary SPFILE using the parameters stored in the PFILE.
8. How to Create SPFILE From PFILE at a Different Location
You can also specify both source and destination locations.
CREATE SPFILE='/u02/spfileprod.ora'
FROM PFILE='/u02/initprod.ora';





******1. Login with sys dba******

******2. Startup Data base******

******3. Create Pfile from SPfile******

<img width="742" height="545" alt="image" src="https://github.com/user-attachments/assets/445430d7-357e-481a-ab6a-0abfd2280f58" />

****Terminal 2.**** 
******Go to dbs Home location with CAT  cat /u01/app/oracle/product/19.0.0/dbhome_1/dbs******
and check with ****l -ltr Pfile**** is created at the bottom

<img width="1495" height="761" alt="image" src="https://github.com/user-attachments/assets/c5b475a0-155c-4f71-afcc-df8d90726057" />


****Terminal 1.****

Creating Pfile from Spile into u02 directory  
******SQL> create pfile='/u02/initprod.ora' from spfile;******
and

******SQL> create spfile='/u02/spfileprod.ora' from pfile='/u02/initprod.ora';******

<img width="1247" height="961" alt="image" src="https://github.com/user-attachments/assets/5c6c9db9-ecff-489d-bbec-69bb9b86bbcb" />

******Terminal 2. To check that the both file are created successfuly in /u02 location******

<img width="1322" height="316" alt="image" src="https://github.com/user-attachments/assets/bba60915-4321-43a1-b1c7-43eaa64d2927" />

























































