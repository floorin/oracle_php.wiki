Automatically, all table columns becomes properties.
To easily understand, let's suppose we are dealing with this table:
```sql
CREATE TABLE EMPLOYEE
(EMPNO NUMBER NOT NULL,
FIRSTNAME VARCHAR(30) NOT NULL,
LASTNAME VARCHAR(30) NOT NULL,
BIRTHDATE NOT NULL,
HIREDATE NOT NULL,
JOB VARCHAR(30) NOT NULL,
SALARY NUMBER(7,2)
)
```
If the instance is $employeeTable=$OCIDB->loadModel('EmployeeModel'), then we'll have these properties:<br>
$employeeTable->empno<br>
$employeeTable->firstname<br>
$employeeTable->birthdate<br>
$employeeTable->hiredate<br>
$employeeTable->job<br>
$employeeTable->salary<br>
<br>
Public methods:<br>
[$employeeTable->findFirst()](https://github.com/floorin/oracle_php/wiki/findFirst)<br>
$employeeTable->find<br>
$employeeTable->fetchTable<br>
$employeeTable->next<br>
$employeeTable->update<br>
$employeeTable->create<br>
$employeeTable->delete<br>
$employeeTable->exportAsArray<br>
$employeeTable->getColumnsInfo<br>
$employeeTable->setDataFormat<br>

