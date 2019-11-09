### find
Return an cursor on given conditions. 
Example:
```php
$employeeTable->find([
		    'conditions' => 'empno = :vempno',
		    'bind'       => [
					":vempno" => 123
				    ]
		    ]);
```
Now you can use **$employeeTable->next()** to get the next row. On every row you can use** $employeeTable->update()** and **$employeeTable->delete()**