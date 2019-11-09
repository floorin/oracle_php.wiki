### exportAsArray
This method is not the same like fetchTable!

**exportAsArray()** is exporting the cursor opened with **find()** method.

Example:
```php
$employeeTable=$OCIDB->loadModel('EmployeeModel');
$employeeTable->find([
"conditions"=>"salary between :sal1 and :sal2"
,"bind"=>[":sal1"=>500,":sal2"=>1000]
]);
die(var_dump($employeeTable->exportAsArray()));
```