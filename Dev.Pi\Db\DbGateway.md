# How to get this instance via Service

You can access its instance by:

    // Use connection config in service.database.php
    $dbGetway = Pi::db();
    $dbGetway = Pi::service('database')->loadDb();
    // Or use custom connection config
    $options = [
        'connection' => [...],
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

    $dbAdapter = Pi::db()->loadDb()->getAdapter('slave');
    $dbAdapter = Pi::db()->loadDb()->getAdapter();



adapter
---------------------

    adapter($type = null)

As same as `getAdapter()`, please refer to this API.



