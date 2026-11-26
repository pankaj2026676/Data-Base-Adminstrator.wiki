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


<html>
<body>
<!--StartFragment--><h2><strong>9. Complete Practical Command Revision</strong></h2><p>Keep these commands in your practical notebook.</p><div><div>
Task | Command
-- | --
Check SPFILE | SHOW PARAMETER SPFILE;
Create default PFILE | CREATE PFILE FROM SPFILE;
Create PFILE at location | CREATE PFILE='/u02/initprod.ora' FROM SPFILE;
Create default SPFILE | CREATE SPFILE FROM PFILE;
Create SPFILE at location | CREATE SPFILE='/u02/spfileprod.ora' FROM PFILE='/u02/initprod.ora';

</div></div><h2><strong>10. Important DBA Interview Questions</strong></h2><p><span><strong>Q1. What is SPFILE?</strong></span></p><p>SPFILE stands for Server Parameter File. It is a binary file that stores Oracle database initialization parameters.</p><p><span><strong>Q2. What is PFILE?</strong></span></p><p>PFILE is a text-based initialization parameter file that can be manually edited.</p><p><span><strong>Q3. What is the main difference between SPFILE and PFILE?</strong></span></p><p>SPFILE is binary and can be modified through SQL commands, whereas PFILE is a text file and can be manually edited.</p><p><span><strong>Q4. How do you check whether Oracle is using SPFILE?</strong></span></p><div><div><pre dir="ltr"><code>SHOW PARAMETER SPFILE;</code></pre></div></div><p><span><strong>Q5. How do you create PFILE from SPFILE?</strong></span></p><div><div><pre dir="ltr"><code>CREATE PFILE FROM SPFILE;</code></pre></div></div><p><span><strong>Q6. How do you create SPFILE from PFILE?</strong></span></p><div><div><pre dir="ltr"><code>CREATE SPFILE FROM PFILE;</code></pre></div></div><p><span><strong>Q7. Can we manually edit SPFILE using VI editor?</strong></span></p><p>No. SPFILE is a binary file. Use SQL commands to modify its parameters. Create a PFILE if manual editing is required.</p><p><span><strong>Q8. Why does a DBA keep a PFILE backup?</strong></span></p><p>It provides a readable backup of database initialization parameters and can help recover or recreate an SPFILE.</p><div></div><h2><strong>11. Practical Lab – Your Oracle 19c VM</strong></h2><p>Practice these tasks in sequence:</p><div><div><p><span><strong>Practical checklist</strong></span></p><div>0/9 completed</div></div><div><div></div></div><div><input type="checkbox" disabled=""><label><span>Connect as SYSDBA</span></label></div><div><input type="checkbox" disabled=""><label><span>Check current SPFILE using SHOW PARAMETER SPFILE</span></label></div><div><input type="checkbox" disabled=""><label><span>Check important database parameters</span></label></div><div><input type="checkbox" disabled=""><label><span>Create PFILE from SPFILE</span></label></div><div><input type="checkbox" disabled=""><label><span>Verify PFILE in /u02/</span></label></div><div><input type="checkbox" disabled=""><label><span>Open PFILE using vi and inspect parameters</span></label></div><div><input type="checkbox" disabled=""><label><span>Create SPFILE from PFILE</span></label></div><div><input type="checkbox" disabled=""><label><span>Verify SPFILE location</span></label></div><div><input type="checkbox" disabled=""><label><span>Understand how Oracle starts using parameter files</span></label></div></div><!--EndFragment-->
</body>
</html>


























































