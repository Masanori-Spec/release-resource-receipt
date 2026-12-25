# ReleaseResourceReceipt — Java版別のデータ資源の供給階層を復元

[配布ZIPをダウンロード](./ReleaseResourceReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Java の Multi-Release JAR (MR-JAR) は、Javaのリリースに応じて同じ論理パスにある別のバージョンの資源を返せます。データ変換・再梱包後、JAR内の資源内容がすべて残っていても、版付きディレクトリの位置が変わるとJava 11/13/17などが読み取る内容や供給階層が変化します。

**ReleaseResourceReceipt** は、署名・コードを含まないデータ資源専用JARの旧版・候補・明示契約を比較する無料オフラインCLIです。候補内の許可済み資源だけを使い、選択したJava版の観測を再現します。選択外のJava版の内容と供給階層、非選択資源、候補Manifestを保持し、変更スロットを最少にします。

English: README.en.md · 技術・一次資料: METHODS.md · 検証: VERIFICATION.md · MIT: LICENSE

## すぐ試す

Python 3.10以上、標準ライブラリのみ。Windowsでは python を py -3 に置き換えられます。

    python releasereceipt.py inspect examples/01_move_payload/candidate.jar
    python releasereceipt.py plan examples/01_move_payload/before.jar examples/01_move_payload/candidate.jar examples/01_move_payload/contract.json my-review
    python releasereceipt.py undo my-review/repaired.jar my-review/undo.json recovered.jar

新規ディレクトリ my-review に report.json、READYなら repaired.jar と undo.json が出ます。HOLDでは report.json のみ。既存ファイル・出力を上書きしません。終了コード0=成功、2=不正入力/I/Oエラー、3=HOLD。

主例：旧資源の版8（基底）、11、17は alpha/beta/gamma。候補は8、13、17です。Java 11〜16を内容一致で保護すると、候補13のbetaを11へ追加する1変更で成立します。供給階層も版11と一致させる examples/02_move_provider では、13の削除も必要で2変更になります。Java 8〜10・17〜21はどちらも候補のままです。

その他、examples/summary.json に21例の一覧を収録。内容が同じで供給階層のみ変わった例、版付きのみの資源、空ファイルと欠落の区別、候補MR無効、版間副作用のためHOLD、名前変更などを比較できます。

## 明示契約を作る

inspect の sha256 と実際の資源パスを確認して、次の構造の契約を作成します。ハッシュは実値に置き換えます。

    {
      "schema": 1,
      "old_sha256": "<旧JAR SHA-256>",
      "candidate_sha256": "<候補JAR SHA-256>",
      "selections": [
        {
          "old": "cfg/measure.properties",
          "candidate": "cfg/measure.properties",
          "targets": [
            {"release": 11, "profile": "payload"},
            {"release": 12, "profile": "payload"}
          ],
          "editable": [
            {"level": 11, "from": [13]},
            {"level": 13, "from": [null]}
          ]
        }
      ]
    }

- release は8〜21の整数。8は基底、9〜21は META-INF/versions/N/ 内の各版
- payload は欠落/存在と資源内容の**バイト一致**、provider はさらに供給レベル（基底8または版）も一致。旧/候補の論理パスを明示対応させるため、改名時は物理パス文字列の完全一致を要求しません
- targets にないJava版は、同じ候補資源の候補時点の provider 観測をそのまま固定（内容だけでなく供給レベルも固定）
- editable の level は変更許可スロット。from は候補スナップショットで同じ論理資源に実在する元スロットの番号、または null（不在への変更）。現状維持は常に許可。旧ファイル内容は参照基準だけで、候補に存在しない内容を生成/コピーしません
- 追加・削除・置換を個々のスロットで数え、最少変更数、削除数最少、固定されたsource番号順で決定。複数選択は一対一対応です。空ファイルは欠落ではありません
- 候補ManifestがMR無効であれば版付き物理資源があっても論理検索に使われません。Manifestは変更しません（ただし許可済み候補版資源を基底へコピーすることは可能）
- すべての選択資源が成立する場合だけ出力。候補の各非選択資源の各物理エントリ、Manifest、既存明示ディレクトリの内容は完全に保持。選択資源内部の未許可スロットは変更しません

report.json の rows[].observations は各Java版の旧/候補・基準となる版・一致可否、edits に追加・置換・削除の計画、resulting_observations に結果を載せます。HOLDでも成立した個別計画が表示されることがありますが、結果は作りません。

動的計画法で各資源の最適な版別観測を解き、その後で全体のJAR構造・サイズ制限を点検。不成立または全体構造制限でHOLD。異なる資源間のファイル/ディレクトリ衝突や全体サイズ制約のため、個別の次善解に戻って大域探索はしません。

## 元に戻す

結果ハッシュ・候補ハッシュを検証し、undo.json のBase64候補原本からJAR全体を完全復元します。変更時のZIP圧縮ワイヤ、ヘッダー、オフセット、外部属性値（例：Java標準出力のゼロ属性を再梱包時に正規化）までは保持しません。無変更なら候補JAR全体が完全一致します。レシートは原本のコピーを含むので候補ファイルと同じように管理してください。認証・署名された証明ではありません。

## 対象範囲

- 実行コード、署名、モジュール、サービス登録、Class-Path、認証情報を含まない資源専用JARのみ。拡張子 txt/csv/tsv/json/properties/xml/yaml/yml/bin/dat/ini
- 論理パスはASCII、各区切り部分64文字まで、全240文字まで。先頭英数字または _、以降英数字 _ . -。絶対パス、親参照、重複名、META-INF配下の論理資源は不可
- Manifestなし（基底検索）または Manifest-Version: 1.0 から始まる単一main section、許可された短いASCII属性。Multi-Release は単一行 true/false（大小文字無視）、省略は無効。一般Manifestの継続行は他の許可済み属性についてのみ認めます
- **実測上の注意**：OpenJDK 21.0.13.1では Multi-Release: tr の次行を「 ue」とした合成Manifestの属性値は true と読めても、JarFile.isMultiRelease() は false でした。本ツールはこの折返し形を拒否し、検証済みの単一行属性のみ判定します
- 8〜21版、1〜128物理エントリ、各256 KiB以下、展開合計8 MiB以下、JAR全体8 MiB以下、選択最大16件。通常の単一ディスクZIP、Stored/Deflate、JAR magic extraまたはextraなし。特殊ZIP、暗号化、シンボリックリンク、ZIP64中央ディレクトリ、余分な末尾データ、非正規名などは対象外
- CLIはJAR内のコードを実行しません。資源内容はバイトとして扱うため、JSON/XML等の内容・意味や連携先の実際の利用可否は検証しません
- 実際に検証したのはJDK21の版指定JarFileとJDK21のURLClassLoader資源検索。Java 8〜20のJVMを個々に実行したわけではありません。独自ClassLoader、複数JARの優先順位、直接版付きパスを開く処理、Java 22以降、MRを強制/無効化するJVM設定、異なるJDK、他OS、実需要は未検証
- SHA-256はファイル識別と逆変換整合性のため。契約の真正性・任意の入力の安全性・書込障害時の原子的確定は保証しません

## 再検証

CLI自体はJava不要。検証だけ既設のJDK21（java と jdk.compiler）が必要です。自作ResourceProbe.javaを一時ディレクトリでコンパイルし、合成JARの資源検索・読み出しのみを行います。

    python -B tests/oracle.py
    python -B tests/guards.py

例の再生成は、examplesを別名退避した展開済みフォルダから python -B tests/fixtures.py を実行。検証結果は verification/ に収録。
