# keycloak-documentation 翻訳プロジェクト

本プロジェクトは、[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)の翻訳プロジェクトです。

## 翻訳手順について

翻訳対象のテキストは、リポジトリ内の [i18nディレクトリ](https://github.com/openstandia/keycloak-documentation-i18n/tree/master/i18n) 以下で `pot`、`po` ファイルとして管理しています。
`pot`、`po`ファイルは、ソフトウェアの国際化ライブラリである[gettext](https://www.gnu.org/software/gettext/)で利用されているテンプレートファイルと翻訳リソースファイルです。対応言語ごとに`po`ファイルを作成し、英語原文に対応する訳文を書いていきます。

翻訳者は`po`ファイル内に訳文を書いていくのが主なタスクになりますが、後述の翻訳支援サービスを利用して編集するため、翻訳者が`po`ファイルを直接触ることは基本ありません。以下、詳細な翻訳フローについて説明します。

## 事前準備

翻訳作業の効率化や用語の統一のため、翻訳支援サービスである[Transifex](https://www.transifex.com)を利用しています。Transifexのアカウントを作成し、[keycloak-documentation-i18n プロジェクトページ](https://www.transifex.com/openstandia/keycloak-documentation-i18n) より翻訳参加を申し込んでください。申込後、Twitterで[@wadahiro](https://twitter.com/wadahiro)宛に一報いただけると助かります(Transifexの通知に気づかない場合がありますので)。
なお、GitHubを利用している方で、翻訳作業をGitHubのコントリビューションに反映したい場合は、GitHubで利用しているメールアドレスをTransifexのアカウントに設定してください(Transifexのアカウント作成時にGitHub連携で作成するとよいでしょう)。

### Transifexアカウント設定の注意点
**[Transifexのユーザ設定](https://www.transifex.com/user/settings/) > アカウント** にて設定した下記項目が、翻訳リソースの `git commit` の `Author` に自動設定されます。

* 氏名(Full name)
* メールアドレス(Email)

`git commit` の `Author` には、`氏名 <メールアドレス>` として自動設定されます。つまり、氏名・メールアドレスがGitのコミット履歴に記録されることになりますので、設定内容に注意してください(公開されて良いものを設定してください)。

なお、コミット(とGitHubへの`git push`)が行われるタイミングは、Transifex上で1つの翻訳リソース内の翻訳をすべて完了またはすべてレビュー完了としたタイミングとなっています。

## 翻訳フロー

1. `翻訳者` [Transifex](https://www.transifex.com/openstandia/keycloak-documentation-i18n/translate/#ja_JP)にアクセスして翻訳対象の一覧画面を開きます。
2. `翻訳者` 翻訳対象の`po`ファイル(Transifexではリソースといいます)をクリックして編集画面を開きます。
3. `翻訳者` Transifex上の編集画面で訳文を書いていき、保存します。
4. 翻訳が一旦完了したリソースは、GitHubに自動連携されてプルリクエストが作成されます。この際、[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)で自動ビルドされ、翻訳レビュー中のHTMLが生成されます。プルリクエストに記載のURLから参照することができます。
5. `翻訳レビュアー` プルリクエストからレビュー対象を選び、TransifexまたはビルドされたHTMLを参照してレビューします。必要に応じて翻訳者にTransifex上で修正依頼またはレビュアー側で修正を行い、Transifexにてレビュー完了ステータスにします。
6. Transifex上でリソース内の翻訳がすべてレビュー完了となると、修正内容が再度GitHubに追加コミットとして連携されます。この際、[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)でまた自動ビルドも行われます。
7. `マージレビュアー` GitHubのプルリクエスト内容を最終確認し、マージします。
8. [CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)で自動ビルドされHTMLが生成され、[開発版の公開先サイト](http://keycloak-documentation.openstandia.jp/develop/ja_JP/index.html)に自動アップロードされます。

※ [CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)のビルド結果の Artifacts からZIPファイルをダウンロードして内容を確認することもできます。

## 翻訳スタイルガイド
[日本翻訳連盟](https://www.jtf.jp/jp/style_guide/styleguide_top.html)で公開されている[JTF日本語標準スタイルガイド（翻訳用）](https://www.jtf.jp/jp/style_guide/pdf/jtf_style_guide.pdf)に従います。

なお、「6. 長いカタカナ複合語は全角中黒または半角スペースで区切る。」については、前者の全角中黒（クライアント・アプリケーション）スタイルで統一します。

## 用語集について

[Transifexで用語集](https://www.transifex.com/openstandia/keycloak-documentation-i18n/glossary/ja_JP/)を作成しています。
翻訳の際に、用語集にある単語・フレーズが登場した場合は用語集に合わせて翻訳してください。
用語集に登録されている場合は、原文中の該当箇所が点線で下線が引かれて表示されるため、簡単に気づくことができます。

用語集に登録した方がよい単語・フレーズがありましたら是非登録してください。

## 翻訳時の注意点

### AsciiDoc記法を訳文でも使用する

以下は、上から ハイライト付き、イタリック、ボールドのスタイルた適用されます。訳文でもそのまま使用してください。

```
`foo`
_bar_
*hoge*
```

以下のような `{}` 囲みは変数の使用箇所になります(自動置換されます)。訳文でもそのまま使用してください。

```
{installguide_name}
```

以下はHTMLリンク用の書式です。`link:http://openid.net/specs/openid-connect-session-1_0.html#ChangeNotification[iframeトリック]` のように訳します。

```
link:http://openid.net/specs/openid-connect-session-1_0.html#ChangeNotification[iframe trick]
```

以下のような変数とHTMLリンクを組み合わせた場合もあります。この場合は、訳語は `link:{installguide_link}[{installguide_name}]` のままとなります。

```
link:{installguide_link}[{installguide_name}]
```

以下はドキュメント内へのリンクですが、`<<_install-boot, インストールと起動>>` のように訳します。

```
<<_install-boot, Installing and Booting>>
```

以下のように、`ifeval～endif` で囲まれている場合があります(po抽出の精度の問題です)。

```
ifeval::[{project_product}==true] Each step is described in more detail ... endif::[] ifeval::[{project_product}==true]
```

これについては、以下の様に訳文には改行を含めてください。

```
ifeval::[{project_product}==true]
Each step is described in more detail ...
endif::[] ifeval::[{project_product}==true]
```

### AsciiDoc変数前後の半角スペースは不要

`{...}`の場合は前後に半角スペースを入れません。

```
{project_name} ログインページが開きます
↓
{project_name}ログインページが開きます
```

`<<...>>`の場合も前後に半角スペースをいれません。

```
インストールを完了し、<<_install-boot, インストールと起動>> のチュートリアル
↓
インストールを完了し、<<_install-boot, インストールと起動>>のチュートリアル
```

`link:{...}[...]`の前後にも半角スペースをいれません。

```
詳しくは link:{installguide_link}[{installguide_name}] ならびに
↓
詳しくはlink:{installguide_link}[{installguide_name}]ならびに
```

### AsciiDocスタイル前後の半角スペースは必要

`` *_` `` で囲まれたスタイル適用の場合は、**常に前後に必ず半角スペースを入れてください**。

```
WAR MODULE NAMEを*vanilla*に書き換えます。
↓
WAR MODULE NAMEを *vanilla* に書き換えます。
```

でないと、スタイルが適用されず、

```
WAR MODULE NAMEを*vanilla*に書き換えます。
```

のようににそのままHTMLでも出力されてしまいます。

また、``[...]`...` `` という表記は以下のように、`[`の前と末尾の`` ` ``の後に半角スペースを入れます。

```
に [command] `admin` としてログインします。
↓
に [command]`admin` としてログインします。
```

### クリック可能なURLリンクの場合は前後に半角スペースは必要

下記のようなURLリンクの場合は**常に半角スペースを前後に入れてください**。でないと、HTML変換時にリンクにならないためです。

```
ブラウザーを開きhttp://localhost:8080/authへ移動します。
↓
ブラウザーを開き http://localhost:8080/auth へ移動します。
```

また、下記のように`[...]`で別名を付けている場合も同様に**半角スペースを前後に入れます**。

```
特に、http://hawt.io[Hawtio]との統合は、Fuseの以前のバージョンでは機能しません。
↓
特に、 http://hawt.io[Hawtio] との統合は、Fuseの以前のバージョンでは機能しません。
```

注意点として、下記のように`{...}`で変数化されておりURLリンクに見えないものもあります。下記例の場合だと、`{adminguide_link}`が`http://...`の置換されるため、**半角スペースを前後に入れる**必要があります。

```
必要な権限については{adminguide_link}[{adminguide_name}]を参照してください。
↓
必要な権限については {adminguide_link}[{adminguide_name}] を参照してください。
```

### 設定値などで使用されている \_REQUIRED\_、\_OPTIONAL\_ は英語のままとする

日本語で \_必須\_、\_任意\_ と訳してしまうと、フォントの問題で斜体になりません。ここは**英語のままで統一します**。

```
`client-keystore` が設定されている場合、これは _必須_ です。
↓
`client-keystore` が設定されている場合、これは _REQUIRED_ です。
```

### トリプルバッククォートに注意
翻訳後の文章が、トリプルバッククォート始まりの場合はAsciidoctorのビルドでエラーとなってしまう問題があります([#965](https://github.com/openstandia/keycloak-documentation-i18n/issues/965))。
回避策として、先頭始まりとなる場合は代わりにシングルバッククォートを利用します。

```
```authorize``` と ```entitlement```
↓
`authorize` と ```entitlement```
```

### 画面操作の指示で使用される単語は英語のままとする

画面内のラベルやボタン名については翻訳せずに、英語のままとしてください。
マニュアル中のキャプチャ画像は英語のままのため、そちらに合わせます。

## 翻訳レビュアーについて

### Transifexのレビュアー権限

翻訳レビュアーはTransifex上で権限の付与をプロジェクト管理メンバーから受ける必要があります。翻訳レビュアーとして協力していただける場合は、[@wadahiro](https://twitter.com/wadahiro) に連絡をいただければと思います。[GitHubのIssue](https://github.com/openstandia/keycloak-documentation-i18n/issues)で連絡していただいても構いません。

### 翻訳レビュー方法

[GitHubのプルリクエスト](https://github.com/openstandia/keycloak-documentation-i18n/pulls)よりレビュー担当を1つ選択してください。プルリクエストのメッセージに、TransifexのURLと翻訳後のHTMLへのリンクが記載されています。スタイルや未翻訳箇所がないかHTMLも見つつ、Transifex上でレビューを行います。

以下、主なレビューポイントです。適宜修正また修正依頼をお願いします。

* 誤字脱字の修正。
* 用語集に合わせて訳語修正。
* Asciidocのスタイルミス修正 (生成されたHTMLの方を見てください)。
* URLリンク切れとなっていないか。
* 未翻訳箇所がないかチェック。ある場合は、該当センテンスに対してTransifex上から`@wadahiro`宛にメッセージを送って下さい。
* 訳文が文脈的におかしい(機械翻訳を活用した場合にありがち)、読んでもすっと頭に入ってこないところの修正（修正方法に悩む場合は、適宜Transifex上のコメントで翻訳担当の方と `@wadahiro` `@ktamura` `@daian183`宛にメッセージを送って下さい。その際、コメントは**問題として追加**で記入してください。

その他何か困ったことがあれば都度、Transifex上のコメントまたは、[GitHubのIssue](https://github.com/openstandia/keycloak-documentation-i18n/issues)で書いていただいても構いません。

なお、Transifex上で1つのリソースを全てレビュー完了としたタイミングで追加されるGitコミットのAuthorに、実施した翻訳レビュアーが設定される場合とされない場合(Authorは翻訳者のまま)があります。おそらく、Transifex側の問題だと考えています。すいませんが、Authorに設定されていないぞ！と怒らないようにお願いします :smile:

### Transifexでのレビュー操作の注意点

Transifex上で担当の1つのリソースを一旦すべてレビュー済みとした後に、誤りに気づいて追加修正したい場合は、一度未レビュー状態に戻した上で修正を行って下さい。

1. 未レビュー状態に戻す
2. 翻訳修正して保存
3. レビュー完了にする

これは、Transifextの仕様で、すべてレビュー完了の状態で修正しても、変更情報がGitHubに通知されないためです。結果、プルリクエストに反映されず、修正した翻訳が反映されません。

## 翻訳対象バージョンの更新方法

翻訳対象であるkeycloak-documentationのバージョンを最新化する方法について説明します。この作業では、Transifex側への原文データの再登録も必要になります。よって、 **Transifexへの原文データのpush作業が必要になるため、管理権限が必要です。TransifexのAPIキーが求められるため、事前に発行しておいてください。**

### 必要なソフトウェアの準備

* `tx` コマンドが使えるように、[Transifex CLI client](https://docs.transifex.com/client/installing-the-client)をインストールしてください。
* パッチ適用版 `po4a` コマンドが使えるように、`docker pull openstandia/keycloak-documentation-i18n:po4a-patch` しておきます。

### 更新手順

`docker run --rm -it -v $(pwd):/build openstandia/keycloak-documentation-i18n:po4a-patch bash` で作業用コンテナのシェルを起動し、以下の流れで更新作業を行います。

1. `develop` ブランチより作業用ブランチを作成します。
2. `rm -rf i18n/pot/*` で旧バージョンのPOTファイルを一旦削除します。
3. `rm -rf source` で旧バージョンのオリジナルソースファイルリポジトリを一旦削除します。
4. `settings.sh` の `SOURCE_REVISION=4.0.0.Beta3` を翻訳対象のタグに更新します。
5. `./update-po4acfg.sh` を実行し、新ソースをclone & checkoutしつつ、`po4a.cfg` を再生成します(同時に、POT格納用のディレクトリが新規に作られます)。
6. `./update-po.sh` を実行し、POTファイルの生成を行います。
7. `./txsetup.sh` を実行し、POTファイルの一覧から `.tx/config` を再生成します。
8. `git add settings.sh i18n/pot/ po4a.cfg .tx/config` を行い、コミット対象の更新ファイルを登録します。**POファイルはコミットに含めません。**
9. 必要であれば、`site/index.html` に記載の翻訳対象バージョンを更新して `git add site/index.html` します。
10. `git commit` します。
11. `git push` して、`develop`ブランチに対してプルリクエストを作成します。
12. ブランチビルドが正常に完了、ブランチプレビューサイト (http://keycloak-documentation.openstandia.jp/<ブランチ名>/) を確認します。
13. `./update-tx.sh develop` を実行し、developブランチ～作業ブランチで更新されたPOTファイル一覧を抽出し、POTの内容(原文データ)をTransifex側に反映します。なお、初回のみ、TransifexのAPIキーを入力する必要があります(`$HOME/.transifexrc`に保存されます)。
14. プルリクエストをマージします。

## 技術的な仕組みについて

[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)は、2017/09/12時点では[AsciiDoc](https://github.com/asciidoc/asciidoc)で書かれています。
本家の更新に翻訳が追随しやすいように、[po4a](po4a.alioth.debian.org)を使ってAsciiDocから翻訳対象のテキスト(`pot`ファイル)を抽出し、管理しています。
また、翻訳支援サービスである[Transifex](https://www.transifex.com)に対して、抽出した`pot`ファイルをリソースとして登録しています。Transifex側で`pot`ファイルを翻訳すると、言語ごとに`po`ファイルが作成されます。この`po`ファイルをGitHubにコミットし、[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)により最終的なHTMLを自動ビルドしています。

詳細な技術的な仕組みについては、[Keycloak by OpenStandia Advent Calendar 2017](https://qiita.com/advent-calendar/2017/keycloak-by-openstandia)にて[OSSドキュメント翻訳を支える技術 (Keycloakを題材に)](https://qiita.com/wadahiro/items/53f50df7241dc7d61d0c)として書いていますのでこちらを参照してください。
