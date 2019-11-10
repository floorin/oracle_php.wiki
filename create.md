### create
Insert a new row in table.<br>
Examples<br>
Insert the current row from the cursor as a new row in table.
```php
$employeeTable->findFirst([
		    'conditions' => 'empno = :vempno',
		    'bind'       => [
					":vempno" => 123
				    ]
                    'order by' => 'birthdate'
		    ]);
//change something
$employeeTable->empno=123;
$employeeTable->lastname='Codreanu';
$employeeTable->firstname='Florin';
//now insert as a new record
$employeeTable->create();//or $employeeTable->create('commit');
```
Just create a new one:
```php
$employeeTable->reset();
$employeeTable->empno=123;
$employeeTable->lastname='Codreanu';
$employeeTable->firstname='Florin';
$employeeTable->create();
``` 
