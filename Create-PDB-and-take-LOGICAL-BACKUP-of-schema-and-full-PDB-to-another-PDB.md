****First . orenv -cdb than sqlplus / as sysdba - startup****
<img width="1187" height="842" alt="image" src="https://github.com/user-attachments/assets/f339f67a-8b08-4ba0-a1b5-d27343f76f67" />

Check data files using ****select name v$datafile;****
<img width="1484" height="597" alt="image" src="https://github.com/user-attachments/assets/a58fac43-8156-490a-86a2-16dbc30bd696" />

Now we will create new pluggable database with name ORCL1 using;-  And check using SHOW PDBS; ORCL1 is created or not.
****CREATE PLUGGABLE DATABASE orcl1 ADMIN USER orcl1admin IDENTIFIED BY orcl1Admin#123****
****FILE_NAME_CONVERT=('/u01/app/oracle/oradata/CDB/pdbseed/','/u01/app/oracle/oradata/CDB/orcl1/'); ****

<img width="1311" height="947" alt="image" src="https://github.com/user-attachments/assets/436a492e-d36b-4e75-8b49-6fbac115a760" />

****As we can see in previous screen shot there is no user table space in orcl1 we have to create manually and for that we have open the database from mount mode using ALTER DATABASE OPEN****

<img width="1437" height="967" alt="image" src="https://github.com/user-attachments/assets/ed057313-b1ed-4b36-a4c6-9bc316835106" />

Now we will create a new user in USERS table space using command - ********create user pankaj identified by oracle default tablespace users quota 2g on users;********
<img width="1106" height="409" alt="image" src="https://github.com/user-attachments/assets/94cb1bc1-d03a-4614-a392-b60ebb693cfc" />

********Now we will create a new listner and TNS with ORCL1.********
<img width="1328" height="972" alt="image" src="https://github.com/user-attachments/assets/3ada7362-eb1d-4211-8ab3-b45fc3ea3b41" />
<img width="1846" height="410" alt="image" src="https://github.com/user-attachments/assets/f094c332-44bd-433a-9e16-d7023df76129" />

******Now connect with new user pankaj and create new table******
<img width="1441" height="934" alt="image" src="https://github.com/user-attachments/assets/3cd8e0ed-19f8-437a-bbd3-fd489821cf0f" />

****Terminal 2.****
****will go to u02 by cd /u02/expdp and delete some files completely with rm *****
<img width="1180" height="961" alt="image" src="https://github.com/user-attachments/assets/0b86de7d-e2c5-4607-9cd6-2d43e258d8c7" />

Terminal 1.
******Will copy the folder path /u01/expdp and create new directory with sha******
<img width="1196" height="554" alt="image" src="https://github.com/user-attachments/assets/c92bd159-9ce5-48df-ab57-d7e144b81467" />

******Now we will export pankaj dmp file to u02/expdp******
**********!expdp system/oracle@orcl1 directory=sha dumpfile=pankaj.dmp schemas=pankaj**********
<img width="1358" height="889" alt="image" src="https://github.com/user-attachments/assets/3ec3398c-d607-4962-bcb4-975d95f575bd" />

****Now will go to container database (cdb) and open pluggable database (pdb) ****
<img width="1209" height="610" alt="image" src="https://github.com/user-attachments/assets/fbbab275-18f6-4398-b96a-214e7a33d8ef" />

********And create new directory SHA in PDB and grant access********
<img width="960" height="199" alt="image" src="https://github.com/user-attachments/assets/86d34ec6-613a-4b47-97c2-86a48110d2db" />

****Terminal 2.****
********check u02/expdp and check ******pankaj.dmp and copy this********

<img width="716" height="125" alt="image" src="https://github.com/user-attachments/assets/20241d35-dd9f-4ec3-943d-46201405be8c" />

********Now import schema to pdb********
<img width="1408" height="965" alt="image" src="https://github.com/user-attachments/assets/19950c5d-10f5-474f-bd6b-208b88b56cfd" />














