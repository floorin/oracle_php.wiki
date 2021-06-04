### paginate
Return an array with result or false if no rows.
Example:
Get page number 4 (with 10 rows in page) over a condition.
```php
$employeeTable->paginate([
		    "conditions" => "salary between :salary1 and :salary2",
		    "bind"       => [
					":salary1" => 1000,
					":salary2" => 5000
				    ],
                    "order by" => "salary",
                    "paginator"  =>[
                                   "nrOfRowsInPage" => 10
                                   "pageNumber" => 4
                                   ]
		    ]);
```

