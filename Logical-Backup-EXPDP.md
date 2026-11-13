<html>
<body>
<!--StartFragment--><h1><span>What is Oracle EXPDP?</span></h1><p><span><span>Oracle EXPDP (Export Data Pump)</span></span><span> is an Oracle utility used to take a </span><span><span>logical backup of database objects and data</span></span><span>.</span></p><p><span>In simple words:</span></p><p><span>EXPDP takes data from your Oracle database and exports it into backup files called </span><code><span>.dmp</span></code><span> (dump files).</span></p><p><span>These files can later be used to import the data into the same database or another database using IMPDP.</span></p><h2><span>1. Understand with an example</span></h2><p><span>Suppose you have an Oracle database:</span></p><div><div><p><span><span>Your Oracle Database</span></span></p><p><span>Production database</span></p></div><div><div><p><span>Tables</span></p></div><div><p><span>Schemas</span></p></div><div><p><span>Data</span></p></div></div><div><div>EXPDP</div><p><span><span>Export Data Pump</span></span></p><p><span>Exports selected database objects and data</span></p></div><div><p><span><span>Backup files</span></span><br><code><span>scott.dmp</span></code><br><code><span>expdp.log</span></code></p></div><div><div>IMPDP</div><p><span><span>Import Data Pump</span></span></p><p><span>Imports the exported objects and data</span></p></div><div><p><span><span>Another Oracle Database</span></span></p><p><span>Restored/imported data</span></p></div></div><h2><span>2. Why do we use EXPDP?</span></h2><p><span>As an Oracle DBA, you use EXPDP for:</span></p><ol><li><div><div><p><span>Taking logical backups of schemas.</span></p></div></div></li><li><div><div><p><span>Taking backups of individual tables.</span></p></div></div></li><li><div><div><p><span>Migrating data from one database to another.</span></p></div></div></li><li><div><div><p><span>Copying data between development, testing and production environments.</span></p></div></div></li><li><div><div><p><span>Keeping exported data for future use.</span></p></div></div></li></ol><h2><span>3. EXPDP and IMPDP difference</span></h2><div><div>
EXPDP | IMPDP
-- | --
Export Data Pump | Import Data Pump
Takes logical backup | Restores/imports exported data
Creates .dmp files | Reads .dmp files
Used for export | Used for import

</div></div><p><span>Easy way to remember:</span></p><ul><li><div><div><p><span><span>EXPDP = Export = Backup</span></span></p></div></div></li><li><div><div><p><span><span>IMPDP = Import = Restore</span></span></p></div></div></li></ul><!--EndFragment-->
</body>
</html>
<img width="649" height="679" alt="image" src="https://github.com/user-attachments/assets/5e6a233b-b995-4d62-8f06-13dabc2f2e5b" />


Terminal 1.
First Login to Sysdba and startup database

<img width="1481" height="545" alt="image" src="https://github.com/user-attachments/assets/26315cc9-7b20-492c-ac9c-9f0fbe88524b" />





Terminal 2.
Check u02 directory is allready available or not
<img width="1683" height="187" alt="image" src="https://github.com/user-attachments/assets/d9f32919-4134-4b7a-9f3b-24b8685e2523" />




Terminal 2.
As we can see above screent shot u02 directory is not available we have to create new one with the name of **(mkdir -p /u02/expdp)** while switching user from oracle to Root using ****SU**** command

<img width="864" height="348" alt="image" src="https://github.com/user-attachments/assets/03fad9f3-d747-48ea-b8a7-266fe355e456" />

Terminal 1.
we will create directory (any name) for example SHA from SQL command in the below screen shot and grant permission of read write,

<img width="1528" height="672" alt="image" src="https://github.com/user-attachments/assets/65fbb4ca-f145-410d-94ce-682e11ea4a3f" />

Terminal 1. Now we run ****(!expdp system/oracle directory=sha dumpfile=scott.dmp logfile=scott.log schemas=scott)****

<img width="1671" height="778" alt="image" src="https://github.com/user-attachments/assets/e3cff7d6-e39f-4dbd-927e-05959d73dc8c" />

Terminal 1. And after that we will take tablespaces backup by using the command (********!expdp system/oracle directory=sha dumpfile=tbs_users.dmp logfile=tbs_users.log tablespaces=users********)

<img width="1378" height="768" alt="image" src="https://github.com/user-attachments/assets/0d0ed802-be17-4756-8cc1-7c15d51c62d3" />

Terminal 1. And we will take table data backup by using the command (********!expdp system/oracle directory=sha dumpfile=scott_emp.dmp logfile=scott_emp.log tables=scott.emp********)

<img width="1439" height="613" alt="image" src="https://github.com/user-attachments/assets/12fe6346-998b-4eca-9b6b-e542686e5d2c" />


Terminal 1. And after all we will take full backup by using the command (**********!expdp system/oracle directory=sha dumpfile=full_prod.dmp logfile=prod.log full=y**********)


<img width="1426" height="965" alt="image" src="https://github.com/user-attachments/assets/c47b670f-39b2-4d07-b7db-bc60f1757da7" />






