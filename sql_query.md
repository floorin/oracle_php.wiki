### sql_query
Suppose we have  **$employeeTable=$OCIDB->loadModel('EmployeeModel')**
We can use **sql_query** as a** $employeeTable method**
```php
$rows=$employeeTable->sql_query(["sql"=>"select empno from EMPLOYEE where salary between 100 and 200"]);
```
But of course, the scope of this method is to be used as method for **$OCIDB**
```php
$rows=$OCIDB->sql_query(["sql"=>"select empno from EMPLOYEE where salary between 100 and 200"]);
```
Binding parameters:
```php
$rows=$OCIDB->sql_query([
                       "sql"=>"select empno from EMPLOYEE where salary between :param1 and :param2"
                       ,"binding"=>[":param1"=>100,":param2"=>200]
]);
foreach($rows as $row){
echo $row['EMPNO'];
}
```