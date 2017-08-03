## Create a repository
- visit https://github.com/new
- change owner to `eggjs`
- repository name should start with `egg-`

## Config stuff

### Enable travis-ci
- visit https://travis-ci.org/profile/eggjs
- click `Sync account`
- find and enable your project
- ![image](https://user-images.githubusercontent.com/227713/28903433-69f032ee-7837-11e7-9d2a-77fc7c9d0ee3.png)

### Settings - Options
- invert select `Wikis`
- invert select `Issues`, only recommend to discuss at https://github.com/eggjs/egg/issues
- invert select `Project`
- invert select `Allow merge commits`

![image](https://user-images.githubusercontent.com/227713/28903297-b8cbec56-7836-11e7-90e4-ca8a17d98dea.png)

### Settings - Branch
- protect `master` branch
  - `Require pull request reviews before merging`
  - `Require status checks to pass before merging` with `continuous-integration/travis-ci`
- ![image](https://user-images.githubusercontent.com/227713/28903322-d2a071a6-7836-11e7-817a-75b1b946a6a1.png)
- ![image](https://user-images.githubusercontent.com/227713/28903548-0d40f532-7838-11e7-860a-1c1c67b581d7.png)

## Init Project

```bash
$ egg-init --type=plugin egg-XXX
$ cd egg-xxx && git init
$ git remote add origin git@github.com:eggjs/egg-XXX.git
```

Then only add LICENSE at first commit at master

```bash
$ git add LICENSE
$ git commit -m 'feat: init project'
$ git push
```

Then enjoy your first implementation at new branch

```bash
$ git checkout -b first
$ # do something
$ git add .
$ git commit -m 'feat: first implementation'
$ git push
```

**Note:**
- Don't forgot to edit `package.json` with repository url.
