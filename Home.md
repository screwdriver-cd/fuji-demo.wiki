Welcome to the fuji-demo wiki!

- [ ] Refresh page to see the change (change to asynch calls)
- [ ] Update node packages and use modern technologies
- [ ] Remove Flickr API token and change it to a secret
- [x] Move https://github.com/screwdriver-cd/fuji-app/tree/heroku to own repo
- [ ] Consider switching to a private key and deploying via `git push -f "git@heroku.com:$HEROKU_APP.git" HEAD:master` so we can get deployment logs; or rewrite the create_tarball.sh script in node.js so the API calls look prettier
- [ ] Use shared steps?
- [ ] Rewrite actual Flickr app to not use supersized css