next
Example:
```php
$employeeTable->find([
		    'conditions' => 'empno = :vempno',
		    'bind'       => [
					":vempno" => 123
				    ]
		    ]);
while($employeeTable->next()){
//do stuff
$employeeTable->salary=$employeeTable->salary+100;
$employeeTable->update();
}
```