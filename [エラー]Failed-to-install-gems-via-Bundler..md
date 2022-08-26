## Heroku pushで``Failed to install gems via Bundler.``
#### エラー内容
Herokuに対してpushを行ったところ以下のエラーが発生
```
$ git push heroku heroku_deploy_#11:main
Enumerating objects: 130, done.
Counting objects: 100% (130/130), done.
Delta compression using up to 8 threads
Compressing objects: 100% (101/101), done.
Writing objects: 100% (130/130), 160.19 KiB | 6.96 MiB/s, done.
Total 130 (delta 18), reused 109 (delta 10), pack-reused 0
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> Building on the Heroku-22 stack
remote: -----> Determining which buildpack to use for this app
remote:  !     Warning: Multiple default buildpacks reported the ability to handle this app. The first buildpack in the list below will be used.
remote: 			Detected buildpacks: Ruby,Node.js
remote: 			See https://devcenter.heroku.com/articles/buildpacks#buildpack-detect-order
remote: -----> Ruby app detected
remote: -----> Installing bundler 2.3.10
remote: -----> Removing BUNDLED WITH version in the Gemfile.lock
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-3.1.2
remote: -----> Installing dependencies using bundler 2.3.10
remote:        Running: BUNDLE_WITHOUT='development:test' BUNDLE_PATH=vendor/bundle BUNDLE_BIN=vendor/bundle/bin BUNDLE_DEPLOYMENT=1 bundle install -j4
remote:        Your bundle only supports platforms ["x86_64-darwin-21"] but your local platform
remote:        is x86_64-linux. Add the current platform to the lockfile with
remote:        `bundle lock --add-platform x86_64-linux` and try again.
remote:        Bundler Output: Your bundle only supports platforms ["x86_64-darwin-21"] but your local platform
remote:        is x86_64-linux. Add the current platform to the lockfile with
remote:        `bundle lock --add-platform x86_64-linux` and try again.
remote:
remote:  !
remote:  !     Failed to install gems via Bundler.
remote:  !
remote:  !     Push rejected, failed to compile Ruby app.
remote:
remote:  !     Push failed
remote: Verifying deploy...
remote:
remote: !	Push rejected to hatsunetsukun.
remote:
To https://git.heroku.com/hatsunetsukun.git
 ! [remote rejected] heroku_deploy_#11 -> main (pre-receive hook declined)
error: failed to push some refs to 'https://git.heroku.com/hatsunetsukun.git'
```

#### 解決方法
エラー文に従ってコマンドを実行
```
$ bundle lock --add-platform x86_64-linux
Fetching gem metadata from https://rubygems.org/..........
Resolving dependencies...
Writing lockfile to /Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/Gemfile.lock
```
これで無事にエラーが解決された。