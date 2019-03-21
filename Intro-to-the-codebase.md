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

Or you can view logs from the backend admin:
http://localhost:8080/hl/backend/system/eventlogs

This page is accessed from the Settings menu at the top right in the backend admin > (LOGS > ) Event logs

October CMS docs that might help:
https://octobercms.com/docs/plugin/components
