# keycloak-documentation 翻訳プロジェクト

本プロジェクトは、[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)の翻訳プロジェクトです。

## 翻訳手順について

翻訳対象のテキストは、リポジトリ内の [i18nディレクトリ](https://github.com/openstandia/keycloak-documentation-i18n/tree/master/i18n) 以下で `po` ファイルとして管理しています。
`po`ファイルは、ソフトウェアの国際化ライブラリである[gettext](https://www.gnu.org/software/gettext/)で利用されているテンプレートファイルと翻訳リソースファイルです。対応言語ごとに`po`ファイルを作成し、英語原文に対応する訳文を書いていきます。

翻訳者は`po`ファイルを作成し訳文を書いていくのが主なタスクになります。なお、`po`ファイルの初回の生成はツールにより自動で行いますので、翻訳者が手動で作成する必要はありません。以下、詳細な翻訳手順になります。

## 事前準備

翻訳作業の効率化や用語の統一のため、[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)というサービスを利用しています。[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)のアカウント作成し、[keycloak-documentation-i18n プロジェクトページ](https://crowdin.com/project/keycloak-documentation-i18n) より翻訳参加を申し込んでください。

## 翻訳手順

1. [Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)から、翻訳する言語をクリックします。
2. 翻訳対象の`po`ファイルをクリックして編集画面を開きます。
3. Crowdin上の編集画面で訳文を書いていき、保存します。
4. 翻訳が完了したファイルは、レビュアーがCrowdin上でチェックします。
5. 翻訳されたファイルは、[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)からGitHubに自動的にプルリクエストが出されます。
4. レビュアーはプルリクエスト内容をレビューし、マージします。
5. [CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)で自動ビルドされ、翻訳後のドキュメントが生成されます。[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)のビルド結果の Artifacts からダウンロードして確認することができます。また、公開先サイト(準備中)に開発版として自動アップロードされます。

## 翻訳スタイルガイド
[日本翻訳連盟](https://www.jtf.jp/jp/style_guide/styleguide_top.html)で公開されている[JTF日本語標準スタイルガイド（翻訳用）](https://www.jtf.jp/jp/style_guide/pdf/jtf_style_guide.pdf)に従います。

なお、「6. 長いカタカナ複合語は全角中黒または半角スペースで区切る。」については、前者の全角中黒（クライアント・アプリケーション）スタイルで統一します。

## 用語集について

[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)で用語集を作成しています。
翻訳の際に、用語集にある単語・フレーズが登場した場合は用語集に合わせて翻訳してください。
用語集に登録されている場合は、原文中の該当箇所が点線で下線が引かれて表示されるため、簡単に気づくことができます。

用語集に登録した方がよい単語・フレーズがありましたら是非登録してください。原文の該当箇所をマウスで選択し、ポップアップメニューより
 **Create Term** をクリックすることで登録できます。

## 翻訳時の注意点

### [AsciiDoc](https://github.com/asciidoc/asciidoc)記法を訳文でも使用する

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

### [AsciiDoc](https://github.com/asciidoc/asciidoc)変数前後の半角スペースは不要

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

### [AsciiDoc](https://github.com/asciidoc/asciidoc)スタイル前後の半角スペースは必要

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

### 画面操作の指示で使用される単語は英語のままとする

画面内のラベルやボタン名については翻訳せずに、英語のままとしてください。
マニュアル中のキャプチャ画像は英語のままのため、そちらに合わせます。

## 技術的な仕組みについて

[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)は、2017/09/12時点では[AsciiDoc](https://github.com/asciidoc/asciidoc)で書かれています。
本家の更新に翻訳が追随しやすいように、[po4a](po4a.alioth.debian.org)を使って[AsciiDoc](https://github.com/asciidoc/asciidoc)から翻訳対象のテキスト(`po`ファイル)を抽出し、管理しています。
