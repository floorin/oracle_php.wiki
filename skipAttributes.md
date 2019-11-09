### skipAttributes
Setup in the model that columns (table) to ignore.
Example:
```php
require('path_to_\OCIdb.php');
class EmployeeModel extends OCIdb{
    public function setSource(){
        $this->_table_name='employee';
        $this->skipAttributes(['birthdate','salary']);
    }    
}

$employees=$OCIDB->loadModel('EmployeeModel');
$rows=$employees->fetchTable([
                             "conditions"=>"rownum<=:nr_of_rec"
                             ,"bind"=>["nr_of_rec"=>5]
                            ]);
die(var_dump($rows));
```