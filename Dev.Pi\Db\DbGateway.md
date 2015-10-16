# How to get this instance via Service

You can access its instance by:

    // Use connection config in service.database.php
    $dbGetway = Pi::db();
    $dbGetway = Pi::service('database')->loadDb();


    // Use custom connection config
    $options = [
        'connection' => [
            'driver'    => 'pdo',
            'dsn'       => 'mysql:host=localhost;dbname=test',
            'username'  => 'test',
            'password'  => 'test',
        ],
        'schema'     => ...,
        ...
    ];
    $dbGetway = Pi::db($options);
    // Or
    $dbGetway = Pi::service('database')->loadDb($options);

# APIs

getAdapter
---------------------

    getAdapter($type = null)

Get Db connection adapter instance.

**Parameters**

  * type

  Get master or slave database connection adapter when type value is `master` or `slave`, if type is given. Or else the database will both be master and slave and its connection adapter instance will be returned.

**Return**

Return value is a `Pi\Db\Adapter\Adapter` instance.

**Examples**

    $dbAdapter = Pi::db()->getAdapter('slave');
    $dbAdapter = Pi::db()->getAdapter();



adapter
---------------------

    adapter($type = null)

As same as `getAdapter()`, please refer to this API.



setTablePrefix
---------------------

    setTablePrefix($prefix)

Set table prefix. This string will prepend before table name, this is a common process in Pi, if your custom table donnot contain prefix, just ignore this method.

**Parameters**

  * prefix

  Table prefix string, such as `pi_`, `x30_`.

**Return**

Gateway instance.

**Examples**

    Pi::db()->setTablePrefix('pi_');



getTablePrefix
---------------------

    getTablePrefix()

Get table prefix already set.

**Return**

Prefix string.

**Examples**

    $tablePrefix = Pi::db()->getTablePrefix();



setCorePrefix
---------------------

    setCorePrefix($prefix)

Pi engine has module table and system table, with table name format as <table prefix>_<module name>_<table name> and <table prefix>_core_<table name> respectively, and the `core_` string is the default core prefix, it just affect the system tables. But this method will not affect Pi's installed table.

**Parameters**

  * prefix

  Core prefix string, such as `core_`, `demo_`.

**Return**

Gateway instance.

**Examples**

    $options = [
        'connection' => [...],
    ];
    $dbGateway = Pi::db($options)->setTablePrefix('')->setCorePrefix('demo_');
    $table     = $dbGateway->model('test')->getTable();

Result is:

    demo_test




getCorePrefix
---------------------

    getCorePrefix()

Get core prefix already set.

**Return**

Prefix string.

**Examples**

    $corePrefix = Pi::db()->getCorePrefix();

Result is

    core_