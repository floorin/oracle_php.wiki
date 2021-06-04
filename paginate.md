### paginate
Return false if no rows or and object with 5 properties.

Example:
Get page number 3 (with 10 rows in page) over a condition.
```php
$result=$employeeTable->paginate([
		    "conditions" => "salary between :salary1 and :salary2",
		    "bind"       => [
					":salary1" => 1000,
					":salary2" => 5000
				    ],
                    "order by" => "salary",
                    "paginator"  =>[
                                   "nrOfRowsInPage" => 10
                                   "pageNumber" => 3
                                   ]
		    ]);
```
and
```php
die(var_dump($result));
```
could result in: 
```php
nrOfRowsInPage: 10
totalPages: 5
totalRows: 44
pageNumber: 3
rows: [{name:"John", salary:1100},{name:"Anne", salary:1110},{name:"Mary", salary:1120}...etc...]
```
