next
Example:
```php
$employeeTable->find([
		    'conditions' => 'empno = :vempno',
		    'bind'       => [
					":vempno" => 123
				    ]
		    ]);
while($employeeTable->rowExists){
//do stuff
$employeeTable->salary=$employeeTable->salary+100;
$employeeTable->update();
$employeeTable->next();
}
```