beginTransaction
Example:
```php
$employeeTable->beginTransaction('SAVEPOINT1');
//do stuff
//then
$employeeTable->rolback();
//or 
$employeeTable->commit();
```