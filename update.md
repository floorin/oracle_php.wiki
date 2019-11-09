### update
Could get a parameter, to indicate if you commit or not data.
```php
$employeeTable->update('commit');
$employeeTable->update('nocommit');
```
If no parameter is passed then is used
```php
private $pAutoCommit = OCI_COMMIT_ON_SUCCESS; //OCI_NO_AUTO_COMMIT or OCI_COMMIT_ON_SUCCESS;
```
Example:
```php
$employeeTable->update();
//more code here
//then
$employeeTable->commit();