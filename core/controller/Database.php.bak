<?php
class Database {
    public static $db;
    public static $con;

    function __construct(){}

    function connect(){
        // Ruta al fichero de configuración
        $configPath = __DIR__ . '/../../config.ini';

        if (!is_readable($configPath)) {
            die('Falta el fichero de configuración config.ini o no tiene permisos de lectura.');
        }

        $cfg = parse_ini_file($configPath, true, INI_SCANNER_TYPED);
        $db  = $cfg['database'] ?? [];

        $host    = $db['host']    ?? 'localhost';
        $dbname  = $db['name']    ?? 'bookmedik';
        $user    = $db['user']    ?? 'bookmedik_user';
        $pass    = $db['pass']    ?? 'bookmedik_pass';
        $charset = $db['charset'] ?? 'utf8mb4';

        $con = new mysqli($host, $user, $pass, $dbname);
        if ($con->connect_error) {
            die('Error de conexión a la base de datos: ' . $con->connect_error);
        }

        if (!$con->set_charset($charset)) {
            error_log('No se pudo establecer el charset ' . $charset . ': ' . $con->error);
        }

        return $con;
    }

    public static function getCon(){
        if(self::$con==null && self::$db==null){
            self::$db = new Database();
            self::$con = self::$db->connect();
        }
        return self::$con;
    }
}
?>
