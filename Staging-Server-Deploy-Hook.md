Intent was to make deploying a change for testing to staging as simple as possible. Workflow was that you develop a branch on your local machine, push it to github if you want to open a PR etc, and when its ready for review push it to deepdream as a remote.

A user named `git` was created on the deepdream staging server. It has a clone of the neuroscout repository. In order to push to `git@deepdream:neuroscout` it ones SSH key will need to be added to `/home/hit/.ssh/authorized_hosts` and an appropriate entry in your local ~/.ssh/config. When ever a push is made to the repository the following `post-recieve` hook is executed by the git user on deep dream:

```
#!/bin/bash
while read oldrev newrev ref
do
    git --work-tree=/var/www/neuroscout --git-dir=/home/git/neuroscout/.git checkout -f $newrev
done

cd /var/www/neuroscout/
docker-compose down
docker-compose up -d
docker-compose exec -T neuroscout bash -c "cd /neuroscout/neuroscout/frontend/ && yarn build"
```

This script causes the most recently pushed commit to be deployed as a working tree to /var/www/neuroscout, the container images to be rebuilt if changed and restarted, and static build to be performed, all of whose output should be seen on the machine doing the pushing.