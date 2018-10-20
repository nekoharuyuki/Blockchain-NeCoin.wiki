# 作業の流れ
* Truffle、Ganache インストール　　
* Ganache 起動
* Truffle プロジェクト初期設定
* Truffle にてコントラクトの作成、デプロイ
* Metamask インストール
* html および js 作成
* Metamask(web3.js) での動作確認
* コントラクト、html、js を適宜修正して再び動作確認のループ　　

# 環境構築
## Truffleインストール
EVM Code 開発フレームワークです。言語は Solidity となります。　　

インストールには npm を使うため、Node.js が必要となります。

`> npm install -g truffle`

## Ganacheインストール
ローカルで動作する Ethereum プライベートブロックチェーンです。
起動するとすぐに ETH を持つアカウントが作成されていたり、ボタン一発でチェーンをリセットしたりなど、開発する上で便利な機能を多く有しています。
こちらは公式サイトからインストーラーを DL してインストールします。
執筆現在、stable バージョンは 1.0.2 となります。

## ETH とは
Ethereum プラットフォーム上で使用される仮想通貨です。
仮想通貨取引所で扱っているものと同名ですが、今回は「プライベート環境の ETH」を扱うので、お金がかかる事はありません。

## Ethereum トランザクションについて
誰かに ETH を送金する。
EVM Code をデプロイする。
デプロイされている EVM Code に書き込みが必要な処理を実行する。
上記を行うとネットワークに対してトランザクションが発行され、その際に少量の手数料を与えておきます。
ネットワーク上では1つまたは複数の未処理トランザクションが1つのブロックにまとめられ、直前のブロック情報を用いて採掘者（マイナー）が計算作業を行い、作業が終わるとブロックが連結されます。
この時点でブロックに含まれているトランザクションは承認され、実行されたものとしてみなされます。
そして計算作業のお礼の一部として、トランザクションに乗せていた手数料が採掘者に与えられます。
この手数料はトランザクションを発行したアドレスから支払われるものなので、例えば Aさんが Bさんに 1.0 ETH 送金する場合、Aさんの財布からは 1.0 + 手数料 ETH が支払われます。
手数料はトランザクションを発行する側が自由に設定できます。高ければ早く承認されやすいです。

## Ganache 起動
インストールした Ganache を起動します。
起動すると 100 ETH 持つアカウントが自動的に 10個 生成されます。

## Truffle プロジェクト構築
### 初期化
まずは適当な場所でプロジェクトデータを作成しましょう。
以下の例では、自身のホームディレクトリ以下にプロジェクトを作成しています。

```
> cd ~  
> mkdir hello_world_solidity  
> cd hello_world_solidity  
> truffle init  
```

こんなツリーが出来上がります。

_hello_world_solidity_  
_├ contracts_  
_│ └ Migrations.sol_  
_├ migrations_  
_│ └ 1_initial_migration.js_  
_├ test_  
_├ truffle-config.js_  
_└ truffle.js_  
contracts の中に Solidity で記述されたプログラムを配置します。クラスのような概念で記述される contract がメインとなるため、コントラクトまたはコントラクトコードと呼ばれます。
Migrations.sol および 1_initial_migration.js は、作成したコントラクトをネットワークにデプロイする際に使用します。truffle 特有のものです。
truffle-config.js および truffle.js は設定ファイルです。詳細は以下で説明します。

### Truffle 設定
設定ファイルは2つありますが、両方とも同じ設定ファイルであるため片方は削除しても構いません。
Ganache と連携するために truffle-config.js または truffle.js を以下のように編集します。

```
module.exports = {   
   networks: { 
       development: {
       host: "localhost",
       port: 7545,
       network_id: "*"
   }
}};
```

ネットワーク名は自由にできますが Truffle のデフォルトネットワーク名 development にしておくとコマンドを短縮できるので便利です。
コンソールへ接続して確認します。

```
> truffle console  
truffle(development)>
```

.exit をタイプするか Ctrl + C を2回押せばコンソールから抜けられます。


***


参考サイト

https://tech.drecom.co.jp/go_to_the_dapps_world/


https://zoom-blc.com/how-to-create-first-dapp