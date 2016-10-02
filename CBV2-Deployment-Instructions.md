- Nginx
- SSL Certificate - @distalx created one using https://certbot.eff.org/
- Kadira
- Codeship - https://codeship.com/projects/160453
- Bitbucket - https://bitbucket.org/distalx/cb-v2-stage
- Github - http://github.com/codebuddiesdotorg/cb-v2-scratch


## ***How to deploy to the STAGING site at http://cbv2-staging.herokuapp.com from a checkout of the github repo:***

First, `heroku repo:purge_cache`.

```
$ git pull heroku master
$ git push heroku master
```

When you type `git remote -v`, you should see:

```
heroku	https://git.heroku.com/cbv2-staging.git (fetch)
heroku	https://git.heroku.com/cbv2-staging.git (push)
origin	https://github.com/codebuddiesdotorg/cb-v2-scratch.git (fetch)
origin	https://github.com/codebuddiesdotorg/cb-v2-scratch.git (push)
```


## ***How to deploy to the PRODUCTION site at http://codebuddies.org:***

We deploy from a private repo on bitbucket (https://bitbucket.org/distalx/cb-v2-stage). DM @linda if you’d like access.

To deploy the project to production from bitbucket, follow the instructions below:

### Bitbucket setup
```
$ git clone https://cbv2@bitbucket.org/distalx/cb-v2-stage.git cb-bitbucket
```
This cb-bitbucket directory is separate from your checkout of the github repo. You can name it whatever you'd like.

Next, you need to add an `origin` and `staging` remote:

```
git remote add origin git@github.com:codebuddiesdotorg/cb-v2-scratch.git
git remote add staging https://cbv2@bitbucket.org/distalx/cb-v2-stage.git
```

Note that if you accidentally type in the wrong URL, you can update the URL by doing something like:

```
git remote set-url origin git@github.com:codebuddiesdotorg/cb-v2-scratch.git
or
git remote set-url staging git@github.com:codebuddiesdotorg/cb-v2-scratch.git
etc.
```

Now on this bitbucket checkout, when you type `git remote -v`, you should see:
```
$ git remote -v
origin	git@github.com:codebuddiesdotorg/cb-v2-scratch.git (fetch)
origin	git@github.com:codebuddiesdotorg/cb-v2-scratch.git (push)
staging	https://cbv2@bitbucket.org/distalx/cb-v2-stage.git (fetch)
staging	https://cbv2@bitbucket.org/distalx/cb-v2-stage.git (push)

```

### Deploy to the bitbucket repo
This is how our deployment cycle works:

1. Contributor X creates a pull request to the Github repo.
2. Contributor Y merges that pull request into the `master` branch.
3. Every few days, we'll deploy a batch of pull requests into the staging site at http://cbv2-staging.herokuapp.com to test the changes. 
4. When we're ready to deploy to the production site, at http://codebuddies.org, we'll follow the steps below.

contributor Y then pull the changes to bitbucket repo into his/her branch
#### On the Bitbucket repo

1) Contributor Y creates a new branch that describes the changes they're going to merge into the `staging` branch on the bitbucket repo.

```
$ git checkout -b new-branch-name
```

2) Contributor Y pulls the latest github `master` into this new branch.
```
$ git pull origin master. 
// Remember that the origin remote points to the github repo.
```

3) Next, Contributor Y will check out the staging branch on the bitbucket repo and pull the latest staging branch changes from the staging remote.
```
$ git checkout staging.
$ git pull staging staging //here the staging remote is pointing to the bitbucket repo.
```

4) Now, Contributor Y will merge in the branch they created earlier into the staging branch, and push to deploy it.
```
$ git merge Y //here Y is a branch where we pulled the code from github master.
git push staging staging // we pushed the code to staging.
```

From here, [Codeship](https://codeship.com/projects/160473) will take over and deploy the code to http://codebuddies.org

5) Just to avoid confusion about which code is deployed on server, @distalx added a release file - so one can simply find out which release is currently on production by 
visiting [https://codebuddies.org/release.txt](https://codebuddies.org/release.txt). For example, the
current release is `0.2.0.24`, and named so because we're on CodeBuddies Version 2 -- so the version is 0.2.0. and the last digits represent the number times we we've deployed. 

As of 7/21/2016, we've deployed 24 times. We can increment this number every time we deploy to production. The file to find and edit is `public/releases.txt` on the `bitbucket` repo.


### Notes: 
We encrypt our settings.json and mup.json files -- they may show up as settings.json.enc or mup.json.enc. Please DM @linda for more instructions if you've changed a value in settings.json or mup.json and need to encrypt the file.

### On the roadmap:
Travis CI -> add so tests can run automatically each time someone submits a pull request

 





