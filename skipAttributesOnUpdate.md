### skipAttributesOnUpdate
When insert new record in table (using ->create() method), you can skip some columns. 
Example:
```php
require('path_to_\OCIdb.php');
class EmployeeModel extends OCIdb{
    public function setSource(){
        $this->_table_name='employee';
        $this->skipAttributesOnUpdate(['birthdate','salary']);
    }    
}
```