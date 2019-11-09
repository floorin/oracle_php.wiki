Automatically, all table columns becomes properties.
To easily understand, let's suppose we are dealing with this table:
CREATE TABLE EMPLOYEE
(EMPNO NUMBER NOT NULL,
FIRSTNAME VARCHAR(30) NOT NULL,
LASTNAME VARCHAR(30) NOT NULL,
BIRTHDATE NOT NULL,
HIREDATE NOT NULL,
JOB VARCHAR(30) NOT NULL,
SALARY NUMBER(7,2)
)
If the instance is $employeeTable=$OCIDB->loadModel('EmployeeModel'), then we'll have these properties:
$employeeTable->empno
$employeeTable->firstname
$employeeTable->birthdate
$employeeTable->hiredate
$employeeTable->job
$employeeTable->salary

