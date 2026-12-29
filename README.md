# HitGrid 1.0.0 ｜ TactLeaf

Windows 11 x64 向け全文検索ソフトの配布専用リポジトリです。個人・法人とも商用利用を含め無料です。登録やライセンス認証は不要です。製品のソースコードは非公開です。

[製品と導入条件](https://tactleaf.com/hitgrid.html) · [操作ガイド](https://tactleaf.com/guide.html) · [FAQ](https://tactleaf.com/faq.html) · [利用条件](https://tactleaf.com/terms.html) · [プライバシー](https://tactleaf.com/privacy.html)

## ダウンロード前に

本文・パス等をインデックスに保存します。アプリ独自の暗号化は行いません。原本の権限が失効しても同じWindowsユーザーが過去の内容を直接読める場合があります。原本と同じ機密性で管理し、本人専用で書き込み可能なローカル固定ドライブに全展開してください。共有フォルダやクラウド同期先は避けてください。

個人所有の文書や、端末への複製が許可された業務文書に利用できます。複製禁止、即時回収が必要な環境、所属組織の規程に反する利用は対象外です。出所を確認できない文書は含めないでください。[削除方法](https://tactleaf.com/guide.html#delete)もご確認ください。

## 取得と照合

[Releases の v1.0.0](https://github.com/TactLeaf/hitgrid-releases/releases/tag/v1.0.0) から HitGrid-1.0.0-win-x64.zip を取得してください。GitHubが自動生成する Source code はこの配布リポジトリの内容です。アプリ本体や同梱Javaの対応ソースは下記の個別ファイルです。

未署名です。Windowsや組織の保護設定は解除しないでください。展開前にZIPのSHA-256を計算し、公式サイトの同じ版および組織が独立に保管した値と照合してください。配布元に疑いがあるときや値が一致しないときは実行しないでください。

| ファイル | SHA-256 |
|---|---|
| HitGrid-1.0.0-win-x64.zip | `49344941E493184E318E471A04490598C1E3997B22EB627024F345A029CA80A5` |
| OpenJDK-21.0.13.1-source.zip | `ECD39A8DCEF2A62E2C03D92554DD70480E4A664EF6C0A451B88857A301DEC406` |

## 同梱Javaと第三者の権利

同じリリースに Microsoft Build of OpenJDK 21.0.13.1+2 の対応ソースを掲載します。製品ZIPの THIRD_PARTY_LICENSES.md、licenses、各JARのMETA-INF、legacy/jre/legal と対応ソースの LICENSE 等をご確認ください。各部品には第三者のライセンスが適用されます。

Windows x64 用の同版JDKから同梱ランタイムを構成する際の jlink 指定です。利用者が実行する必要はありません。

```text
jlink --add-modules java.base,java.desktop,java.logging,java.naming,java.management,jdk.crypto.ec,jdk.charsets,jdk.unsupported --strip-debug --no-man-pages --no-header-files --compress=zip-6 --output legacy/jre
```

## ご連絡

[一般フィードバック](https://tactleaf.com/feedback.html)は受付準備中です。個別サポートは提供していません。セキュリティ上の問題、個人情報、法務・事業に関する連絡は[専用窓口の案内](https://tactleaf.com/faq.html#special-contact)をご確認ください。原本や機密情報を送付しないでください。
