- Nginx
- SSL Certificate - @distalx created one using https://certbot.eff.org/
- Kadira
- Codeship - https://codeship.com/projects/160453
- Bitbucket - https://bitbucket.org/distalx/cb-v2-stage
- Github - http://github.com/codebuddiesdotorg/cb-v2-scratch


###How to deploy to the staging site at cbv2-staging.herokuapp.com from a checkout of the github repo

- $ git pull heroku master
- $ git push heroku master

`git remote -v`

```
heroku	https://git.heroku.com/cbv2-staging.git (fetch)
heroku	https://git.heroku.com/cbv2-staging.git (push)
origin	https://github.com/codebuddiesdotorg/cb-v2-scratch.git (fetch)
origin	https://github.com/codebuddiesdotorg/cb-v2-scratch.git (push)
```


###Production deployment

We deploy from a private repo on bitbucket (https://bitbucket.org/distalx/cb-v2-stage). DM @linda if you’d like access.

To deploy the project to production from bitbucket, follow the instructions below:

Bitbucket setup
```
$ git clone https://cbv2@bitbucket.org/distalx/cb-v2-stage.git cb-bitbucket
```

On Github
```
$ git remote add bitbucket https://cbv2@bitbucket.org/distalx/cb-v2-stage.git
```

//deploy to the bitbucket repo
```
$ git push bitbucket master:<your branch on bitbucket>
```

On the bitbucket checkout
```
$ git checkout -b <your branch> (if you don't already have a branch named after your username here; otherwise, just check out your branch. For example, @linda would often do `git checkout linda`)
$ git pull origin <your branch>
$ git checkout staging
$ git pull
$ git merge <your branch>
$ git push origin staging
```

Note: 
We encrypt our settings.json and mup.json files -- they may show up as settings.json.enc or mup.json.enc. Please DM @linda for more instructions if you've changed a value in settings.json or mup.json and need to encrypt the file.

On the roadmap
Travis CI -> add so tests can run automatically each time someone submits a pull request

 





