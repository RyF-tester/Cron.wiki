`php
<?php

    error_reporting(0);
    include('Cron.php');//include class Cron

    $cron_with_file = Cron::App('some_file.php', 10);//Execute the file every 10 seconds
    $cron_with_function = Cron::App(my_func, 20); //Execute the function every 10 seconds

    function my_func(){
        echo 123;
    }
?>
`