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
_**$employeeTable->empno**_<br>
_**$employeeTable->firstname**_<br>
_**$employeeTable->birthdate**_<br>
_**$employeeTable->hiredate**_<br>
_**$employeeTable->job**_<br>
_**$employeeTable->salary**_<br>
<br>
Public methods:<br>
[$employeeTable->findFirst()](https://github.com/floorin/oracle_php/wiki/findFirst)<br>
[$employeeTable->find()](https://github.com/floorin/oracle_php/wiki/find)<br>
[$employeeTable->create()](https://github.com/floorin/oracle_php/wiki/create)<br>
[$employeeTable->update()](https://github.com/floorin/oracle_php/wiki/update)<br>
[$employeeTable->delete()](https://github.com/floorin/oracle_php/wiki/delete)<br>
[$employeeTable->next()](https://github.com/floorin/oracle_php/wiki/next)<br>

$employeeTable->fetchTable<br>
$employeeTable->exportAsArray<br>
$employeeTable->getColumnsInfo<br>
$employeeTable->setDataFormat<br>

