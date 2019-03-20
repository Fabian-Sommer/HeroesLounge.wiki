To add logging in the php:
```
use Log;
// ...
Log::info('HI FROM ' . __FILE__);
```

And then you can see those logs like so:
```
tail -f /opt/lampp/htdocs/hl/storage/logs/system.log
```

October CMS docs that might help:
https://octobercms.com/docs/plugin/components
