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

