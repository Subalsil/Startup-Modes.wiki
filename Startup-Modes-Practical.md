[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? jeet
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Sep 28 14:50:44 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup nomount;
ORACLE instance started.

Total System Global Area 1358954336 bytes
Fixed Size		    8896352 bytes
Variable Size		  805306368 bytes
Database Buffers	  536870912 bytes
Redo Buffers		    7880704 bytes
SQL>  show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfilejeet.ora

SQL> shu immediate 
ORA-01507: database not mounted


ORACLE instance shut down.
SQL> startup nomount pfile=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initjeet.ora
ORACLE instance started.

Total System Global Area 1358954336 bytes
Fixed Size		    8896352 bytes
Variable Size		  805306368 bytes
Database Buffers	  536870912 bytes
Redo Buffers		    7880704 bytes
SQL> show parameter spfile

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string
SQL> show parameter db_block_size

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
db_block_size			     integer	 8192
SQL> show parameter control_file

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
control_files			     string	 /u01/app/oracle/oradata/JEET/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/JEET/contro
						 l02.ctl
SQL> alter database mount;

Database altered.

SQL> select name,open_mode from v$database;

NAME	  OPEN_MODE
--------- --------------------
JEET	  MOUNTED

SQL> alter database open;

Database altered.

SQL> select username from dba_users;

USERNAME
--------------------------------------------------------------------------------
SYS
SYSTEM
XS$NULL
DBSNMP
APPQOSSYS
GSMCATUSER
MDDATA
DBSFWUSER
SYSBACKUP
REMOTE_SCHEDULER_AGENT
GGSYS

USERNAME
--------------------------------------------------------------------------------
ANONYMOUS
GSMUSER
HR
SYSRAC
GSMROOTUSER
CTXSYS
OJVMSYS
DVSYS
DVF
SI_INFORMTN_SCHEMA
AUDSYS

USERNAME
--------------------------------------------------------------------------------
GSMADMIN_INTERNAL
DIP
ORDPLUGINS
LBACSYS
MDSYS
OLAPSYS
SYSKM
ORDDATA
OUTLN
SYS$UMF
ORACLE_OCM

USERNAME
--------------------------------------------------------------------------------
SCOTT
XDB
WMSYS
SYSDG
ORDSYS

38 rows selected.

SQL> select * from scott.emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800
	20

      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300
	30

      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500
	30


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7566 JONES      MANAGER	      7839 02-APR-81	   2975
	20

      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400
	30

      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850
	30


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450
	10

      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000
	20

      7839 KING       PRESIDENT 	   17-NOV-81	   5000
	10


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0
	30

      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100
	20

      7900 JAMES      CLERK	      7698 03-DEC-81	    950
	30


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000
	20

      7934 MILLER     CLERK	      7782 23-JAN-82	   1300
	10


14 rows selected.

SQL> 
