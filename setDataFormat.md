### setDataFormat
Setup the format mask for date type columns.

Example:
```php
$employeeTable=$OCIDB->loadModel('EmployeeModel');
$employeeTable->setDataFormat('dd.mm.yyyy');
$rows=$employeeTable->fetchTable([
"conditions"=>"salary between :sal1 and :sal2"
,"bind"=>[":sal1"=>500,":sal2"=>1000]
]);
die(var_dump($rows));
```