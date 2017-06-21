## Redis Backup

#### Save

1. Navigate to redis install `cd C:\inetpub\redis`.
1. Enter the `redis-cli`. 
1. Execute the `BGSAVE` command. You should see `Background saving started`.
1. Execute `LASTSAVE` to make sure the process is done. 
1. A `dump.rdb` file should be generated as a sibling to the `redis-cli` executable.

#### Load

1. Navigate to redis install `cd C:\inetpub\redis`.
1. Enter the `redis-cli`. 
1. Execute the `CONFIG get dir` command.
1. Move the file to the output of the prior command.
1. Restart the `Redis` service.

[Reference](http://www.tutorialspoint.com/redis/redis_backup.htm)
