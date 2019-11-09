### sql_query
Suppose we have  **$employeeTable=$OCIDB->loadModel('EmployeeModel')**
We can use **sql_query** as a** $employeeTable method**
```php
$employeeTable->sql_query("select empno from EMPLOYEE where salary between 100 and 200");
```
But of course, the scope of this method is to be used as method for **$OCIDB**
```php
$OCIDB->sql_query("select empno from EMPLOYEE where salary between 100 and 200");
```