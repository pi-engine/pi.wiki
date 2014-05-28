Features
========
* Page to display generated invitation link
* HTTP API:
  * Get invitation link
  * Get inviter info
* Allowed developer to customize link generator

Design
======

Databases
---------

* user_inviter

  |Description|Field|Type|Length|Default value|More|
  |:--:|:--:|:----:|:-----------:|:---------:|:--:|
  |Unique ID|id|unsigned int|10|NULL|Unique, Not null, auto_increment|
  |User ID|uid|unsigned int|10|0|Not null|
  |Inviter ID|inviter|unsigned int|10|0|Not null|
  |Source|source|varchar|255|' '|Not null, which mode do user get the registeration link, email ? direct link ...|
  |Active|active|tinyint|1|0|Not null|
  |Create time|time_created|unsigned int|10|0|Not null|
  |Site appkey|appkey|varchar|32|' '|Not null, which site the user send the invitation|

  * **Unique key**
      * uid

  * **Key**
      * uid_appkey_active
      * source

Link Generator Classes
----------------------

** Folder structure **

  * Namespace: `Module\User\Inviter`
    * `AbstractInviter`
    * `DirectLink`
    * `Email`
  * Namespace: `Custom\User\Inviter` (Considering latter)
    * `Msn`
    * `Mobile`
    * `Qq`
    * `Twitter`
    * ...

** Class methods **

  * `generate()`
    * Generate invitation link, include the `ikey` params, required
  * `resolve()`
    * Resolve params `ikey` from registeration link into `uid`, `appkey` and `source`, required
  * `render()`
    * Render HTML tags displayed in invitation page for user to copy its link, required
  * `send()`
    * Send message to invitee if necessary, optional

