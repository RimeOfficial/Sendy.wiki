# Custom Chef Recipes
**Repository URL** `https://github.com/RimeOfficial/opsworks-cookbooks`  
**Deploy:** `composer::install`, `cronjobs::default`

## Custom JSON
```json
{
  "custom_env": {
    "cron_jobs": [
      {
        "name"    : "send_email_test error_php",
        "minute"  : "*/5", "hour" : "*", "day" : "*", "month" : "*", "weekday" : "*",
        "command" : "php /srv/www/sendy/current/scheduled.php > /dev/null 2>&1"
      }
    ]
  }
}
```