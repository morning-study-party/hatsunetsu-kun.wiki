#### エラー内容
static_pagesコントローラーを追加してから``rails s``を行ったところ以下のエラーに遭遇した。
```
Webpacker can't find application.js in /Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/public/packs/manifest.json. Possible causes:
1. You want to set webpacker.yml value of compile to true for your environment
   unless you are using the `webpack -w` or the webpack-dev-server.
2. webpack has not yet re-run to reflect updates.
3. You have misconfigured Webpacker's config/webpacker.yml file.
4. Your webpack configuration is not creating a manifest.
Your manifest contains:
{
}
```

#### 解決方法
1, nodeのバージョンが古くてyarnとwebpackのインストールがうまく行ってなかったのが原因
確認してみると以下のようにインストールが成功してなかった。
```
$ yarn install
yarn install v1.22.18
[1/4] 🔍  Resolving packages...
[2/4] 🚚  Fetching packages...
error An unexpected error occurred: "https://registry.yarnpkg.com/object.assign/-/object.assign-4.1.4.tgz: incorrect data check".
info If you think this is a bug, please open a bug report with the information provided in "/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/yarn-error.log".
info Visit https://yarnpkg.com/en/docs/cli/install for documentation about this command.
```
```
Installing all JavaScript dependencies [5.4.3]
         run  yarn add @rails/webpacker@5.4.3 from "."
yarn add v1.22.18
[1/4] 🔍  Resolving packages...
[2/4] 🚚  Fetching packages...
error An unexpected error occurred: "https://registry.yarnpkg.com/object.assign/-/object.assign-4.1.4.tgz: incorrect data check".
info If you think this is a bug, please open a bug report with the information provided in "/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/yarn-error.log".
info Visit https://yarnpkg.com/en/docs/cli/add for documentation about this command.
Installing webpack and webpack-cli as direct dependencies
         run  yarn add webpack@^4.46.0 webpack-cli@^3.3.12 from "."
```

2, nodeを最新版に変更
以下のコマンドで最新版のnodeを使用するように変更
```
$ nodebrew use v18.8.0
use v18.8.0
```
しかし、最新すぎてもエラーーが発生した。
```
$ bundle exec rails webpacker:compile
Compiling...
Compilation failed:
node:internal/crypto/hash:71
  this[kHandle] = new _Hash(algorithm, xofLen);
                  ^

Error: error:0308010C:digital envelope routines::unsupported
    at new Hash (node:internal/crypto/hash:71:19)
    at Object.createHash (node:crypto:133:10)
    at module.exports (/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/webpack/lib/util/createHash.js:135:53)
    at NormalModule._initBuildHash (/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/webpack/lib/NormalModule.js:417:16)
    at handleParseError (/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/webpack/lib/NormalModule.js:471:10)
    at /Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/webpack/lib/NormalModule.js:503:5
    at /Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/webpack/lib/NormalModule.js:358:12
    at /Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/loader-runner/lib/LoaderRunner.js:373:3
    at iterateNormalLoaders (/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/loader-runner/lib/LoaderRunner.js:214:10)
    at iterateNormalLoaders (/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/loader-runner/lib/LoaderRunner.js:221:10)
    at /Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/loader-runner/lib/LoaderRunner.js:236:3
    at context.callback (/Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/loader-runner/lib/LoaderRunner.js:111:13)
    at /Users/tsunemiyuusuke/workspace/apps/hatsunetsu-kun/node_modules/babel-loader/lib/index.js:59:71
    at process.processTicksAndRejections (node:internal/process/task_queues:95:5) {
  opensslErrorStack: [ 'error:03000086:digital envelope routines::initialization error' ],
  library: 'digital envelope routines',
  reason: 'unsupported',
  code: 'ERR_OSSL_EVP_UNSUPPORTED'
}

Node.js v18.8.0
```

3, nodeを対応可能なバージョンに変更
バージョンを少し下げる
```
$ nodebrew install-binary v16.17.0
```
yarnとwebpackを改めてインストールする。最後に以下のコマンドでcompileを実行
```
bundle exec rails webpacker:compile
```
以上でエラーは解決できた。

#### 参考記事
https://prograshi.com/framework/rails/webpackermanifestmissingentryerror/
