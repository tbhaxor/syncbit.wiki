Syncbit is originally a website backup toolkit, can be used for backing up any directory you want. It uses SSH and SFTP to backup or restores files. It is mainly used for instant transferring files from one server to a different website.

## Motivation 

It all starts back then when my friend asked to take the WordPress websites backup and restore it to a different server. I thought there would be 2 - 3 sites, it would have been done in few mins. But there were more than 20 websites. Later a client asked me to migrate its ~30 websites (non WordPress) from their staging server to different servers. 

That time I knew it was too much and was boring to execute the same commands again. Also, few websites needed some different actions before and after restoring. On top of everything, I hate repetitions. We are humans, not programmed robots, right? 

So I come up with an idea to use SSH and SFTP to automate this boring stuff with the flexibility (yes, hooks)

## Features
1. Support YAML config to execute backup operations
2. Advanced debug logging for finding problems or issuing the bug reports
3. Use the CPU efficiently using threads
4. Support connection adaptors to create connection pools to reuse the connection rather than connection again for new backup
5. Support both global and scoped execution hooks to execute system commands on the server before or after the events