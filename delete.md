### delete
Example:
```php
$employeeTable->delete();
```
Could get a parameter, to indicate if you commit or not data.<br>
```php
$employeeTable->delete('commit');
$employeeTable->delete('nocommit');
```
If no parameter is passed then is used **pAutoCommit** property.
```php
private $pAutoCommit = OCI_COMMIT_ON_SUCCESS; //OCI_NO_AUTO_COMMIT or OCI_COMMIT_ON_SUCCESS;
```