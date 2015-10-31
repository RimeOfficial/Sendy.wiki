# App **Sendy**
#### Application Source
**App source type** Git  
**Repository URL** https://github.com/RimeOfficial/Sendy.git  
**Branch/Revision** master  

#### Data Sources
**Data source type** RDS  
**Database instance** mydbinstance  
**Database name** sendy  

# Custom Chef Recipes
**Repository URL** `https://github.com/RimeOfficial/opsworks-cookbooks`  
**Deploy:** `composer::install`, `cronjobs::default`

## Custom JSON
```json
{
  "custom_env": {
    "cron_jobs": [
      {
        "name"    : "scheduled",
        "minute"  : "*/5", "hour" : "*", "day" : "*", "month" : "*", "weekday" : "*",
        "command" : "php /srv/www/sendy/current/scheduled.php > /dev/null 2>&1"
      },
      {
        "name"    : "import-csv",
        "minute"  : "*/1", "hour" : "*", "day" : "*", "month" : "*", "weekday" : "*",
        "command" : "php /srv/www/sendy/current/import-csv.php > /dev/null 2>&1"
      },
      {
        "name"    : "autoresponders",
        "minute"  : "*/1", "hour" : "*", "day" : "*", "month" : "*", "weekday" : "*",
        "command" : "php /srv/www/sendy/current/autoresponders.php > /dev/null 2>&1"
      }
    ]
  }
}
```