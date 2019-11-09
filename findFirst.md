### findFirst
Example
```php
$employeeTable->findFirst([
		    'conditions' => 'empno = :vempno',
		    'bind'       => [
					":vempno" => 123
				    ]
                    'order by' => 'birthdate'
		    ]);
```
Return first row (and just one row) from table on given conditions.<br>
You can update this row.
```php
$employeeTable->salary=$employeeTable->salary+100;
$employeeTable->update();
//use then $employeeTable->commit(); to persist data, or $employeeTable->update('commit');
```