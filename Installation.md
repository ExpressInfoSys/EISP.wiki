To install EISP on a new client:
1. Restore DB EISP.
2. Install/Run EISP cnk file for GP.
3. Execute create table scripts for the IMAGE tables.
4. In GP, create user EISPortal.
5. Execute user scripts (this creates user EISUser and links it to EISPortal).

For each company:
1. In GP add user EISPortal to each company to have access.
2. Execute VIEW script in the companies db.