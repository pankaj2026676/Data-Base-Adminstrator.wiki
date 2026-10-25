<img width="1485" height="1059" alt="image" src="https://github.com/user-attachments/assets/34242725-367c-43d1-872d-da1a7b01d5cc" />

<html>
<body>
<!--StartFragment--><h1><span>Oracle </span><span>Database </span><span>Architecture: </span><span>UPDATE </span><span>and </span><span>COMMIT</span></h1><h2><span>Step-by-step </span><span>written </span><span>explanation</span></h2><p><span>We </span><span>will </span><span>use </span><span>the </span><span>same </span><span>example </span><span>as </span><span>your </span><span>flowchart </span><span>to </span><span>understand </span><span>how </span><span>Oracle </span><span>works </span><span>internally.</span></p><div><div><pre dir="ltr"><code>UPDATE emp
SET ename = 'AA'
WHERE empno = 100;

COMMIT;</code></pre></div></div><p><span>Initially, </span><span>the </span><code><span>EMP</span></code> <span>table </span><span>contains:</span></p><div><div>
EMPNO | ENAME | SAL
-- | -- | --
100 | A | 2000

</div></div><p><span>Our </span><span>goal </span><span>is </span><span>to </span><span>change </span><span>the </span><span>employee </span><span>name </span><span>from </span><code><span>A</span></code> <span>to </span><code><span>AA</span></code><span>.</span></p><!--EndFragment-->
</body>
</html>

Step 1: User sends the SQL query
The user executes the UPDATE statement using SQL Developer or SQL*Plus.

Oracle receives the request through a server process, which handles the user's database request.
Step 2: Syntax check
Oracle checks whether the SQL statement follows the correct SQL grammar.

Correct syntax:
UPDATE emp SET ename = 'AA' WHERE empno = 100;


Incorrect syntax:
UPDTE emp SET ename = 'AA';


The second statement contains a spelling error in UPDATE.

Remember: Syntax check means checking whether the SQL is written correctly.

Step 3: Semantic check
Oracle checks whether the SQL refers to valid database objects and whether the user has the required permissions.

For example, Oracle checks:
- Does the EMP table exist?
- Does the ENAME column exist?
- Does the user have permission to update the table?
Oracle uses database metadata, available through the Data Dictionary Cache and related dictionary structures, to help validate these details.

Remember: Syntax checks the grammar; semantic checks the meaning and validity of the statement.

Step 4: Read the database block
Oracle needs to find the row where EMPNO = 100.

The row is stored inside a database block. Oracle checks the Database Buffer Cache, which is part of the SGA.
- If the required block is already in memory, Oracle can use it.
- If it is not in memory, Oracle reads it from the relevant datafile into the Buffer Cache.
Oracle then locates the required employee row.

Remember: The Buffer Cache holds copies of database blocks in memory.

<html>
<body>
<!--StartFragment--><h2><span>Step </span><span>5: </span><span>Undo </span><span>information </span><span>and </span><span>data </span><span>modification</span></h2><p><span>Oracle </span><span>prepares </span><span>undo </span><span>information </span><span>so </span><span>it </span><span>can </span><span>reverse </span><span>the </span><span>change </span><span>if </span><span>necessary.</span></p><p><span>In </span><span>our </span><span>example:</span></p><ul><li><div><div><p><span>Original </span><span>value: </span><code><span>A</span></code></p></div></div></li><li><div><div><p><span>New </span><span>value: </span><code><span>AA</span></code></p></div></div></li></ul><p><span>Oracle </span><span>records </span><span>the </span><span>old </span><span>value </span><span>in </span><span>undo </span><span>information </span><span>and </span><span>changes </span><span>the </span><span>row </span><span>in </span><span>the </span><span>Buffer </span><span>Cache.</span></p><div><div>
Before | After
-- | --
ENAME = A | ENAME = AA

</div></div><p><span>The </span><span>modified </span><span>block </span><span>is </span><span>called </span><span>a </span><span><span>dirty </span><span>block</span></span> <span>because </span><span>it </span><span>has </span><span>changed </span><span>in </span><span>memory </span><span>but </span><span>has </span><span>not </span><span>yet </span><span>been </span><span>written </span><span>to </span><span>the </span><span>datafile.</span></p><p><span>Undo </span><span>information </span><span>is </span><span>stored </span><span>in </span><span>undo </span><span>segments, </span><span>whose </span><span>blocks </span><span>are </span><span>managed </span><span>through </span><span>the </span><span>Buffer </span><span>Cache </span><span>and </span><span>persisted </span><span>in </span><span>the </span><span>undo </span><span>tablespace's </span><span>datafiles.</span></p><!--EndFragment-->
</body>
</html>

Step 6: Redo entry is generated
Oracle generates redo information describing the changes made to the database.

The redo information is placed in the Redo Log Buffer, which is another part of the SGA.

Redo information helps Oracle recover changes if the database experiences a failure.

Remember the difference:
- Undo: Helps reverse changes and supports read consistency.
- Redo: Helps reproduce changes during recovery.

Step 7: COMMIT and LGWR
When the user executes:
COMMIT;


Oracle commits the transaction.

The LGWR (Log Writer) background process writes the required redo records, including the commit record, from the Redo Log Buffer to the online redo log files.

Once the required redo is safely written to the online redo logs, Oracle can confirm that the transaction has committed successfully.

Oracle also manages an SCN (System Change Number) associated with the commit. The SCN identifies a database change point.

Important: COMMIT does not require DBWn to write the modified data block to the datafile immediately.

Step 8: DBWn writes the dirty block later
The DBWn (Database Writer) background process writes dirty blocks from the Database Buffer Cache to the corresponding datafiles.

This writing happens when Oracle needs to free buffers or when other database writing conditions require it, such as checkpoints.

For our example, DBWn eventually writes the modified block containing ENAME = 'AA' to the datafile.

The write may happen after the COMMIT has already succeeded.

<html>
<body>
<!--StartFragment--><h2><span>Step </span><span>9: </span><span>Final </span><span>result</span></h2><p><span>After </span><span>the </span><span>transaction </span><span>commits, </span><span>the </span><span>updated </span><span>value </span><span>is </span><span>visible </span><span>to </span><span>subsequent </span><span>queries </span><span>in </span><span>accordance </span><span>with </span><span>Oracle's </span><span>transaction </span><span>and </span><span>read-consistency </span><span>rules.</span></p><div><div><pre dir="ltr"><code>SELECT * FROM emp WHERE empno = 100;</code></pre></div></div><p><span>Expected </span><span>result:</span></p><div><div>
EMPNO | ENAME | SAL
-- | -- | --
100 | AA | 2000

</div></div><p><span>The </span><span>transaction </span><span>is </span><span>committed, </span><span>the </span><span>required </span><span>redo </span><span>is </span><span>recorded </span><span>in </span><span>the </span><span>online </span><span>redo </span><span>logs, </span><span>and </span><span>DBWn </span><span>writes </span><span>the </span><span>dirty </span><span>block </span><span>to </span><span>the </span><span>datafile </span><span>when </span><span>required.</span></p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2><span>Quick </span><span>revision </span><span>table</span></h2><div><div>
Component | Function
-- | --
Server Process | Handles the user's SQL request
Library Cache | Caches SQL statements and execution plans
Data Dictionary Cache | Caches database metadata
Database Buffer Cache | Holds database blocks in memory
Undo | Supports rollback and read consistency
Redo Log Buffer | Holds redo records in memory
LGWR | Writes redo records to online redo logs
DBWn | Writes dirty blocks to datafiles
SCN | Identifies a database change point
Datafiles | Store database data on disk
Online Redo Logs | Store redo records for recovery
SGA | Shared memory used by the Oracle instance

</div></div><!--EndFragment-->
</body>
</html>

Three rules to remember
1. Buffer Cache → Datafiles = DBWn
2. Redo Log Buffer → Online Redo Logs = LGWR
3. COMMIT does not mean the dirty block is immediately written to the datafile.


































































































































