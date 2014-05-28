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

**Folder structure**

  * Namespace: `Module\User\Inviter`
    * `AbstractInviter`
    * `DirectLink`
    * `Email`
  * Namespace: `Custom\User\Inviter` (Considering latter)
    * `Msn`
    * `Message`
    * `Qq`
    * `Twitter`
    * ...

**Class methods**

  * `generate()`
    * Generate invitation link, include the `ikey` params, required
  * `resolve()`
    * Resolve params `ikey` from registeration link into `uid`, `appkey` and `source`, required
  * `render()`
    * Render HTML tags displayed in invitation page for user to copy its link, required
  * `send()`
    * Send message to invitee if necessary, optional

Controller & Action
-------------------

* Front
  * InviteController
    * indexAction
      * Description: show links or forms for inviting users
      * Template: invite-index.phtml
    * sendAction
      * Description: process invitation sending

Configuration
-------------

* enable_invite
  * Whether to display the invitation page or provide invitation link
* invite_mode
  * Invitation mode allowed
* invite_end_time
  * When to end invitation activity, the inviter will still saved, but it will be disabled, therefore other site cannot fetch the inviter info

HTTP API
--------

* /api/user/invite/get-link
  * Desc: get invitation link
  * Params:
    * `appkey`: appkey of site, required
    * `uid`: user id, optional, current logged user ID will be used if this parameter is not set
    * `mode`: which mode link needed, optional, default value is `direct-link`, its value should be:
       * direct-link
       * email
  * HTTP authorization
    * username
    * password
  * Return
    * JSON string
      * status: request status
      * data: link address string
  * Example:
* /api/user/invite/get
  * Desc: get inviters info
  * Params:
    * `uid`: invitee user ID, optional
    * `appkey`: site appkey, optional
    * `inviter`: inviter user ID, optional
    * `source`: invitation mode, optional
    * `active`: is active, optional
  * HTTP authorization
    * username
    * password
  * Return:
    * JSON
      * status: request status
      * data:
        * inviter: inviter user ID
        * uid: invitee user ID
        * source: invitation mode
        * appkey: site appkey
        * time_created: registeration time of invitee
        * active: is active
  * Example:
* /api/user/invite/send
  * Desc: send invitation message if needed
  * Params:
    * `mode`: which mode is used to send message (e.g. : email, message), required
    * `content`: message content, optional, template in user module will be used if it not be set
  * Return
    * JSON
      * status: request status or message sending status
  * Example:
