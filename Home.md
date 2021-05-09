Welcome to the TestingAutomation wiki!

1. docker run -v /var/lib/ghost/content  --entrypoint "bin/sh" --name data-ghost deploysoft/ghost-backup:3.3.0
2. docker run -p 2368>2368 --volumes-from data-ghost deploysoft/ghost:3.3.0
3. git clone https://github.com/jandresboyaca/TestingAutomation.git
4. cd  TestingAutomation
5. npm i
6. node_modules/.bin/cypress run
7. **enjoy it :)**


