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
}
```