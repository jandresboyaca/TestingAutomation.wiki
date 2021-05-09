Welcome to the TestingAutomation wiki!

docker run -v /var/lib/ghost/content  --entrypoint "bin/sh" --name data-ghost deploysoft/ghost-backup:3.3.0
<br>
docker run -p 2368>2368 --volumes-from data-ghost deploysoft/ghost:3.3.0

