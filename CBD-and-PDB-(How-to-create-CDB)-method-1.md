<img width="1026" height="664" alt="image" src="https://github.com/user-attachments/assets/a3f44c71-803a-4e88-8958-390f9aeb9d56" />

<html>
<body>
<!--StartFragment--><p dir="auto"><strong>CDB and PDB Definitions</strong> (Oracle Multitenant Architecture)</p><h3 dir="auto" data-markdown-heading=""><strong>CDB – Container Database</strong></h3><p dir="auto">A <strong>Container Database (CDB)</strong> is a special type of Oracle database that can hold multiple independent databases inside it.</p><ul dir="auto">
<li>It is the <strong>physical database</strong> from the operating system’s point of view.</li>
<li>It contains:<ul>
<li><strong>CDB$ROOT</strong> → the root container (stores Oracle metadata and common users)</li>
<li><strong>PDB$SEED</strong> → a read-only template used to create new PDBs</li>
<li>Zero or more <strong>Pluggable Databases (PDBs)</strong></li>
</ul></li>
<li>All PDBs share the same Oracle instance (SGA + background processes).</li>
</ul><h3 dir="auto" data-markdown-heading=""><strong>PDB – Pluggable Database</strong></h3><p dir="auto">A <strong>Pluggable Database (PDB)</strong> is a portable, self-contained database that lives inside a CDB.</p><ul dir="auto">
<li>It appears to applications and users as a <strong>separate, independent database</strong>.</li>
<li>Each PDB has its own:<ul>
<li>Schemas</li>
<li>Tablespaces (SYSTEM, SYSAUX, UNDO, TEMP, USERS, etc.)</li>
<li>Datafiles</li>
<li>Users and objects</li>
</ul></li>
<li>PDBs can be easily <strong>plugged in</strong> or <strong>unplugged</strong> from a CDB (moved between servers).</li>
</ul><h3 dir="auto" data-markdown-heading="">Simple Analogy</h3>


<div data-markdown-table="" dir="ltr"><div><div>
Concept | Analogy
-- | --
CDB | A large apartment building
CDB$ROOT | The building’s management office
PDB$SEED | An empty model apartment
PDBs | Individual apartments (PROD, ORCL, SHA…)

</div></div><div data-pdf-exclude=""></div></div><h3 dir="auto" data-markdown-heading="">Key Point</h3><ul dir="auto">
<li>From the application’s view → each <strong>PDB</strong> looks like a normal database.</li>
<li>From the OS / DBA view → everything runs inside one <strong>CDB</strong>.</li></ul><!--EndFragment-->
</body>
</html>


<img width="1208" height="641" alt="image" src="https://github.com/user-attachments/assets/83ddb923-3aee-479e-8b6e-69c9042db2fb" />


<img width="744" height="790" alt="image" src="https://github.com/user-attachments/assets/125ad246-b6c8-4a8b-8dc6-f70569a24270" />


<img width="1146" height="802" alt="image" src="https://github.com/user-attachments/assets/a319ee33-a9f4-421f-be33-70ea2a911a20" />


<img width="1163" height="804" alt="image" src="https://github.com/user-attachments/assets/071df893-c98b-4449-ae32-2615127bf288" />


<img width="1093" height="783" alt="image" src="https://github.com/user-attachments/assets/1cd993f6-618d-42de-a5e5-84ef9800b6d1" />


<img width="1297" height="793" alt="image" src="https://github.com/user-attachments/assets/825a5cf6-0d9b-4a5e-860c-ee615ef5cfa0" />


<img width="1209" height="834" alt="image" src="https://github.com/user-attachments/assets/807a9815-0f07-44e5-929d-fe50e4db1d25" />


<img width="1238" height="795" alt="image" src="https://github.com/user-attachments/assets/c7a08caa-4b45-4a57-88a3-7ab251200043" />


<img width="1269" height="794" alt="image" src="https://github.com/user-attachments/assets/b1e5701b-d206-4e92-9657-0f9bb6f89cb4" />


<img width="1150" height="766" alt="image" src="https://github.com/user-attachments/assets/8cd2b1a7-2d73-4c43-80e3-cb114201a58d" />


<img width="1291" height="767" alt="image" src="https://github.com/user-attachments/assets/4e77f5b5-3b41-4946-880b-cad85e05865d" />


<img width="1333" height="793" alt="image" src="https://github.com/user-attachments/assets/e8a851f4-6aca-42a9-a97c-7df0f3cb8aa9" />


<img width="1115" height="780" alt="image" src="https://github.com/user-attachments/assets/bd6c7705-7a7e-4bad-a00e-4d90cf61e3ff" />


<img width="1241" height="776" alt="image" src="https://github.com/user-attachments/assets/41442e92-6d87-45bd-bf19-d8366f139768" />


<img width="1153" height="786" alt="image" src="https://github.com/user-attachments/assets/9c421d12-d131-44a4-ab7f-ed576936004f" />

To check the all existed database or new database (CDB) was created or not
Command is = ****cat /etc/oratab****

<img width="1080" height="839" alt="image" src="https://github.com/user-attachments/assets/71b7f11d-4e63-4cd8-a87b-9921af30a22b" />

Now set enviorment using 
. oraenv
CDB (SID name)
sqlplus / as sysdba
startup

<img width="869" height="584" alt="image" src="https://github.com/user-attachments/assets/dfa6d836-16c5-421e-bcac-e64c449ed804" />

Now check container database using
****show pdbs;****

<img width="843" height="302" alt="image" src="https://github.com/user-attachments/assets/c60846b8-3d97-4e92-8389-7a44779b4062" />

********All PDBs share the same Oracle instance (SGA + background processes + spfile, control files, redo log files and alert log files).********

<img width="1181" height="697" alt="image" src="https://github.com/user-attachments/assets/6f3ec378-73e6-4645-9eff-be794dad6b6e" />

<img width="1550" height="355" alt="image" src="https://github.com/user-attachments/assets/8ecbc533-aab4-4988-b876-d1aedeb6f73d" />


<img width="1379" height="967" alt="image" src="https://github.com/user-attachments/assets/9f6114a7-fc99-4a20-9837-549fb6d611fd" />

**********Now will connect cdb and pdb through listner**********
******First we need to create listner and tns with name of cdb pdb******
To know the ip address will use command in oracle user

**********ifconfig********** and we can use localhost.localdomain in both tns and listner

<img width="862" height="505" alt="image" src="https://github.com/user-attachments/assets/d93c2615-091d-4558-9cc7-d02048aa3e04" />

listner creation from sql
!netmgr  - listner window will open - 
local  -  +  click
listner - +  click
database services  - 
database 1 - global database name - cdb   SID - cdb, 
Database 2 - global database name - pdb - SID - cdb
Go to FILE and save net work configuration.

1.
<img width="786" height="661" alt="image" src="https://github.com/user-attachments/assets/bb45fcef-3ac0-4374-802f-47614d51d9d0" />

2. database 1
<img width="787" height="651" alt="image" src="https://github.com/user-attachments/assets/338a70b0-651b-4e1a-bd77-18753f6086e8" />

3. database 2.
<img width="777" height="654" alt="image" src="https://github.com/user-attachments/assets/72295c95-d1ba-4169-8642-72808e05bf23" />

4. to save go to file and select save network configuration
<img width="780" height="648" alt="image" src="https://github.com/user-attachments/assets/7a3da6be-4272-467d-b9e6-3758a3fdd08c" />

AND NOW TNS CONFIGURATION
1. Click on Servicing name than - + (green) - Net service name CDB  - TCP/IP (Internet protocol) - Next - Host name - IP address or Localhost.localdomain - Port number 1521 - next - service name - cdb - finish - file - save network configuration
2. Same with pdb
Click on Servicing name than - + (green) - Net service name PDB  - TCP/IP (Internet protocol) - Next - Host name - IP address or Localhost.localdomain - Port number 1521 - next - service name - pdb - finish - file - save network configuration

1.
<img width="1002" height="648" alt="image" src="https://github.com/user-attachments/assets/98164440-9479-40e0-85bc-4ccdd64ae4da" />
2.
<img width="995" height="633" alt="image" src="https://github.com/user-attachments/assets/15ec4c82-55ac-4f6a-ac63-5e00b74f2bce" />
3.
<img width="992" height="642" alt="image" src="https://github.com/user-attachments/assets/6e9bb086-09b7-47af-a89d-bc640d78afea" />
4.
<img width="993" height="654" alt="image" src="https://github.com/user-attachments/assets/f56e6e72-116d-4a7d-83bc-1b3447e8a352" />
5. 
<img width="808" height="675" alt="image" src="https://github.com/user-attachments/assets/6e0c95c9-e347-4fc3-88e6-2c09b60fb3a6" />

<img width="1582" height="955" alt="image" src="https://github.com/user-attachments/assets/d488befe-a671-40fc-8348-8a22f066e7a6" />

<img width="1516" height="527" alt="image" src="https://github.com/user-attachments/assets/a33850bf-ed91-4a57-aebf-62352230ff06" />

<img width="1362" height="898" alt="image" src="https://github.com/user-attachments/assets/bec4bc15-f7dc-4d05-92c6-e6219f2c6b71" />

<img width="1462" height="962" alt="image" src="https://github.com/user-attachments/assets/16daf8ac-8fcb-4d14-af68-4290046a2e5b" />

















