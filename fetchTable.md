### fetchTable
Getting all rows from a table for given conditions. The maximum number of rows is limited to private property **MAXIMUM_PREFETCH_NUMBER**

**fetchTable()** will return all rows, instead **find()** will get you a cursor where you can use **next()** method.

Example
```php
$employeeTable=$OCIDB->loadModel('EmployeeModel');
$rows=$employeeTable->fetchTable([
"conditions"=>"salary between :sal1 and :sal2"
,"bind"=>[":sal1"=>500,":sal2"=>1000]
]);
die(var_dump($rows));
```