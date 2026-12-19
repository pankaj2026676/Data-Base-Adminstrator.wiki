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