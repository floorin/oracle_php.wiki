Automatically, all table columns becomes properties.
To easily understand, let's suppose we have this table (Oracle, of course):
```sql
CREATE TABLE EMPLOYEE
(EMPNO NUMBER NOT NULL,
FIRSTNAME VARCHAR(30) NOT NULL,
LASTNAME VARCHAR(30) NOT NULL,
BIRTHDATE DATE NOT NULL,
HIREDATE DATE NOT NULL,
JOB VARCHAR(30) NOT NULL,
SALARY NUMBER(7,2)
)
```
If the instance is **$employeeTable**, like below:
```php
require('path_to_\OCIdb.php');
class EmployeeModel extends OCIdb{
    public function setSource(){
        $this->_table_name='employee';
    }    
}
$employeeTable=$OCIDB->loadModel('EmployeeModel')
```
then, $employeeTable will get automatically these properties:<br>
**$employeeTable->empno**<br>
**$employeeTable->firstname**<br>
**$employeeTable->birthdate**<br>
**$employeeTable->hiredate**<br>
**$employeeTable->job**<br>
**$employeeTable->salary**<br>
<br>
Additionally, other useful properties will be available:
<br>
**$employeeTable->_error_code**<br>
**$employeeTable->_error_message**<br>
**$employeeTable->arrColsInfo**<br>
<br>
Public methods:<br>
[$employeeTable->findFirst()](https://github.com/floorin/oracle_php/wiki/findFirst)<br>
[$employeeTable->find()](https://github.com/floorin/oracle_php/wiki/find)<br>
[$employeeTable->create()](https://github.com/floorin/oracle_php/wiki/create)<br>
[$employeeTable->update()](https://github.com/floorin/oracle_php/wiki/update)<br>
[$employeeTable->delete()](https://github.com/floorin/oracle_php/wiki/delete)<br>
[$employeeTable->next()](https://github.com/floorin/oracle_php/wiki/next)<br>
[$employeeTable->setDataFormat()](https://github.com/floorin/oracle_php/wiki/setDataFormat)<br>
[$employeeTable->beginTransaction()](https://github.com/floorin/oracle_php/wiki/beginTransaction)<br>
[$employeeTable->rollback()](https://github.com/floorin/oracle_php/wiki/rollback)<br>
[$employeeTable->commit()](https://github.com/floorin/oracle_php/wiki/commit)<br>
[$employeeTable->fetchTable()](https://github.com/floorin/oracle_php/wiki/fetchTable)<br>
[$employeeTable->exportAsArray()](https://github.com/floorin/oracle_php/wiki/exportAsArray)<br>
[$employeeTable->skipAttributes()](https://github.com/floorin/oracle_php/wiki/skipAttributes)<br>
[$employeeTable->skipAttributesOnCreate()](https://github.com/floorin/oracle_php/wiki/skipAttributesOnCreate)<br>
[$employeeTable->skipAttributesOnUpdate()](https://github.com/floorin/oracle_php/wiki/skipAttributesOnUpdate)<br>
[$employeeTable->sql_query()](https://github.com/floorin/oracle_php/wiki/sql_query)<br>
$employeeTable->getColumnsInfo<br>

