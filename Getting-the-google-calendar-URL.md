1.) Make the calendar public

![](https://dl.dropboxusercontent.com/u/2844569/keep/make_cal_pub.png)

2.) Copy the calendar ID (on calendar settings page) and place it in the url string of the room.

![](https://dl.dropboxusercontent.com/u/2844569/keep/address.png)

```
$rooms[] = array(
        'name' => 'rpi-example-sign', 
        'type' => 3, // 3 = google calendar
        'logon_name' => '', //for exchange room
        'pass' => '', //for exchange room
        'url' => 'p7828btt9q478h7pfesp64iq6c@group.calendar.google.com',
        'group' => 'business-hours', 
        'rpi' => array ('rpi-example-screen',), 
        'bldg' => 'business-hours', 
        `);  
```