[![简体中文](https://lamp23333.github.io/badge/zh-hans_off.svg)](./README.zh-hans.md)
[![繁體中文](https://lamp23333.github.io/badge/zh-hant_off.svg)](./README.zh-hant.md)
[![English](https://lamp23333.github.io/badge/en_off.svg)](./README.md)
![日本語](https://lamp23333.github.io/badge/ja_on.svg)

<!-- https://img.shields.io/badge/简体中文-AAAAAA?style=for-the-badge -->
<!-- https://img.shields.io/badge/繁體中文-AAAAAA?style=for-the-badge -->
<!-- https://img.shields.io/badge/English-AAAAAA?style=for-the-badge -->
<!-- https://img.shields.io/badge/日本語-555555?style=for-the-badge -->

# dsh-termux-fix

[![license](./badge/license.svg)](./LICENSE)
[![dsh](./badge/dsh.svg)](https://www.deepseek.com/harness)
[![website](./badge/website.svg)](https://lamp23333.github.io/dshtermux)
[![android](./badge/android.svg)](https://developer.android.google.cn/about)

<!-- https://img.shields.io/badge/License-MIT-A31F34?style=flat-square -->
<!-- https://img.shields.io/badge/Made_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white -->
<!-- https://img.shields.io/badge/Official_Website-555555?style=flat-square -->
<!-- https://img.shields.io/badge/Powered_by-Android-3DDC84?style=flat-square&logo=android&logoColor=white -->

**ワンクリックパッチスクリプト** — [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) を Android 上の Termux 環境で正常に動作させるためのものです。

> [!NOTE]
> 注意：本プロジェクトは、Termux 上で動作するスクリプトのみを提供するものであり、DeepSeek Harness のプラグインではありません。

`気に入っていただけたら GitHub にスターをお願いします！`

## なぜ必要なのか

Android 端末で Termux を使って DeepSeek Harness をデプロイすると、さまざまな問題に直面します。

## クイックスタート

### 前提条件

- Android 端末 + [Termux](https://termux.dev/)
- 端末の空き容量は 1.5 GB 以上を確保することを推奨します（`node-pty` と `flock` はその場でコンパイルします。不足している場合は警告のみで、中止はしません）。
- Node.js は DeepSeek Harness の要件を満たす必要があります。v0.3.0 以降では Node.js v24.22.3 以上の v24 系、または v26.13.1 以上のバージョンが必要です（v25.x は非対応）。スクリプトはパッチ適用前に、DeepSeek Harness が宣言する `engines.node` を読み取って確認します。
- 17〜20 番目と 23 番目の項目（CUA、ripgrep、Office / PDF 変換、PowerShell）には追加コンポーネントが必要です：これはオプション範囲で、`patch` / `install` / `all` の問いに y と答えるか `patch 2` で自動インストールされます。詳細は「備考」として参照。
- `pkg install` が遅い、または失敗する場合は、`termux-change-repo` でより近いミラーに切り替えられます。
- 初回インストールにはネットワーク接続（npm registry）が必要です。ダウンロードが遅い場合は `npm config set registry <ミラーURL>` でより速いミラーに切り替えることができます。設定が反映されたかは `npm config get registry` で確認できます。

### 1. パッチをダウンロードして取り込む

まず、Termux に curl と unzip がインストールされていることを確認してください。

```bash
pkg install -y curl unzip
```

**方法 1**：直接ダウンロードする

```bash
curl -O https://raw.githubusercontent.com/lamp23333/dsh-termux-fix/main/apply-dsh-patches.sh
```

**方法 2**：手動でダウンロードして Termux に取り込む

1. リポジトリの zip ファイルまたは `apply-dsh-patches.sh` を端末のストレージにダウンロードして、パッチファイルを取得します。
2. Termux でストレージへのアクセスを許可します。
```bash
termux-setup-storage
```
（実行するとアクセス許可を求めるダイアログが表示されるので、「許可」をタップします）

3. パッチファイルをホームディレクトリ（つまり `~`、すなわち `/data/data/com.termux/files/home`）に取り込みます。

- 単一ファイルをコピーして取り込む：
```bash
cp /storage/emulated/0/[パッチのあるフォルダ]/apply-dsh-patches.sh ~/
```

または

- リポジトリの zip パッケージを展開して取り込む：
```bash
cd ~
unzip /storage/emulated/0/[リポジトリの zip パッケージのあるフォルダ]/dsh-termux-fix-main.zip

# 展開後のファイルは ~/dsh-termux-fix-main/apply-dsh-patches.sh にあります

# Termux のホームディレクトリへ移動
cp ~/dsh-termux-fix-main/apply-dsh-patches.sh ~/
```

### 2. DeepSeek Harness をインストールする

> 初回インストールは、次のコマンドを実行するだけで完了します：
>
> ```bash
> bash ~/apply-dsh-patches.sh all
> ```

> 段階的に進めることもできます。
>
> まず、実行環境の依存パッケージと前提パッチ、DeepSeek Harness をインストールします：
> ```bash
> bash ~/apply-dsh-patches.sh install
> ```
> 次に、現在の状態を確認します：
> ```bash
> bash ~/apply-dsh-patches.sh status
> ```
> 「ステージ 2/3」と表示されることを確認してください。
>
> 最後に残りのパッチを適用します：
> ```bash
> bash ~/apply-dsh-patches.sh patch
> ```

### 3. DeepSeek Harness を起動する

```bash
cd ~/workspace   # 専用のディレクトリで起動することを推奨します
dsh web
```

### 4. DeepSeek Harness を更新する

更新方法はインストールと同じです。更新後は、パッチを再適用してください。

### 備考

パッチが `pkg install` でインストールするパッケージ：
```
実行時：node nodejs bash proot sed grep tar gzip diffutils findutils coreutils
ビルド時：clang make python pkg-config（`ld` がない場合は binutils も自動で追加します）
```

以下のコンポーネントはオプション範囲に属します：`patch` / `install` / `all` で「オプションの依存関係もインストールするか」に y と答える、または `patch 2` を実行すると自動で入ります。入れなくても動作に支障はありません。

- Android CUA（17・18 番目の項目）：`android-tools`（adb）と、端末側で一度「USB デバッグを許可」をタップしての認可が必要です。非 ASCII テキストの入力には ADBKeyboard 入力メソッド（`com.android.adbkeyboard/.AdbIME`、実行時に上流 senzhk/ADBKeyBoard からダウンロードして adb でインストールし、有効化のみで既定にはしません）も必要です。
- ワークスペース検索（19 番目の項目）：`ripgrep`（`$PREFIX/bin/rg` を提供）。
- Office / PDF（20 番目の項目）：`poppler`、Python Office パッケージ（pypdf / python-docx / openpyxl / python-pptx）、および `libreoffice-kit-wasm@0.2.4`（展開約 146M、dsh の node_modules に配置）。
- PowerShell（23 番目の項目）：`dotnet-runtime-8.0` + PowerShell 7.4.22（NuGet）+ 自前ビルドの `libpsl-native.so` + `$PREFIX/bin/pwsh`。インストール後も既定では無効です —— PowerShell は公式の Windows 専用既定であり、それ以外のプラットフォーム（Android を含む）は一律 bash が既定で、切り替えるには dsh 内の 32 か所の `process.platform` ゲートを自分で入れ替える必要があります。

## バックアップと復元

> [!IMPORTANT]
> このセクションで扱うのは**データ全体のバックアップ**です。パッチ適用時に作成されるスナップショットは別途 `~/dsh-patch-backups/` に保存され、`restore` コマンドでロールバックします。

> 以下は簡易的なバックアップ手順です。詳細な使い方は `help` または `backup --list` を参照してください。

### 1. バックアップ

```bash
bash ~/apply-dsh-patches.sh backup --all
```

成果物は `~/dsh-backups/[YYYYmmdd-HHMMSS]/` に作成され、次のファイルが含まれます：
```
sessions.tar.gz    # セッションと添付ファイル
settings.tar.gz    # 設定と識別情報（.credentials.yaml を含む）
patches.tar.gz     # パッチ成果物
workspace.tar.gz   # ワークスペース
plugins.tar.gz     # プラグインの依存関係と状態
MANIFEST.txt       # 日時、バージョン、データディレクトリ、範囲、復元方法
```

### 2. 復元

- 単一ファイルを復元：
```bash
tar -xzf ~/dsh-backups/[YYYYmmdd-HHMMSS]/<name>.tar.gz -C ~
```

- すべて復元：
```bash
for f in ~/dsh-backups/[YYYYmmdd-HHMMSS]/*.tar.gz; do tar -xzf "$f" -C ~; done
```

山かっこ内はご自身の値に置き換えてください。

> [!WARNING]
> `settings.tar.gz` にはログイン認証情報などのプライベートな情報が含まれます。他人に配布しないでください！

## アンインストール

> 以下は簡易的なアンインストール手順です。詳細な使い方は `help` または `uninstall --list` を参照してください。

### 1. アンインストール前に削除範囲を確認する（実行はされません）

```bash
bash ~/apply-dsh-patches.sh uninstall
```

### 2. アンインストールを実行する

削除する範囲は、範囲一覧の番号で指定します。

- 番号を 1 つだけ指定：
```bash
bash ~/apply-dsh-patches.sh uninstall 2
```

- 複数の番号を指定：
```bash
bash ~/apply-dsh-patches.sh uninstall 1 3
```

- DSH とパッチのデータをすべて消去：
```bash
bash ~/apply-dsh-patches.sh uninstall --all
```

> [!WARNING]
> データはかけがえのないものです。アンインストールは慎重に行ってください！

### 備考

アンインストーラーは次のものには触れません：`node` / `npm` / `pnpm` などの pkg 依存パッケージ、npm キャッシュ（`~/.npm/_cacache`、`~/.local/share/pnpm/store`）、`~/.agents`、`~/node_modules`、`~/workspace`、`~/package.json`、およびバックアップとキャッシュのディレクトリ（`~/dsh-backups`、`~/dsh-patch-backups`、`~/sharp-wasm`、`~/dsh-install-logs`）。削除が必要な場合はご自身で行ってください。

## コマンド

引数を指定しない場合は、使い方の説明（`help`）を表示します。

| コマンド | 役割 |
| --- | --- |
| `status` | 環境の状態を表示 |
| `doctor` | 環境の状態について詳細なレポートを表示 |
| `patch` | パッチをインストール（1/2 のスコープ指定可。引数なしではオプション依存関係を尋ねます） |
| `install` | DeepSeek Harness のみをインストール |
| `all` | DeepSeek Harness とパッチをインストール |
| `channels` | DeepSeek Harness の最新バージョンを確認 |
| `backup` | データをバックアップ |
| `restore` | パッチのスナップショットにロールバック |
| `uninstall` | DeepSeek Harness とパッチをアンインストール |
| `help` | 使い方の説明を表示 |

## パッチの詳細

| # | ファイル / 変更 | 解決する問題 |
|---|-------------|---------------|
| 1 | `~/.gyp/include.gypi` | node-pty のコンパイル時に `android_ndk_path` が未定義でエラーになり、DeepSeek Harness がインストールできない |
| 2 | `~/.npmrc` | npm のデフォルトレジストリが遅い／失敗する（npmmirror に切り替え） |
| 3 | `~/.bashrc` | `dsh` コマンドが見つからない（PATH に `~/bin` を追加） |
| 4 | `~/dsh-link-fix.js` | f2fs ファイルシステムはハードリンクを禁止しているため、セッション保存時に `EACCES` が出る |
| 5 | `~/bin/dsh` | HMR プラグインがクラッシュする（`--expose-internals` が必要）。あわせて権限モード（`DSH_PERMISSION_MODE`、既定値は `danger-full-access`）を設定する |
| 6 | `~/bin/bwrap-proot` | サンドボックスバックエンドが存在しない（bwrap が使えないため proot に切り替え） |
| 7 | `~/.dsh/profiles/web/cordis.patch.yml`（データディレクトリ。`$DSH_HOME` に従う） | サンドボックスの runnerCommand インジェクション |
| 8 | `dsh-subprocess-local`（動的検出） | ターミナルチェックがクラッシュする（プラットフォーム判定で Android が拒否される） |
| 9 | `dsh-terminal-bash`（動的検出） | PTY の起動に失敗する（shellPath のデフォルトが `/bin/bash`） |
| 10 | `node_modules/@img/sharp-wasm32` | sharp には android-arm64 用のネイティブバイナリがなく、起動時に読み込み失敗を報告する（attachment-local） |
| 11 | `auth-token`（動的検出） | `dsh web` がブラウザを自動で開いた後、authentication required で止まる |
| 12 | `node-addon-require-builtin`（JS フォールバック）+ `dsh-experimental-inspector`（互換パッチ） | 公式に android-arm64 のネイティブ成果物がなく、DeepSeek Harness の起動時に `No usable native binding found` が出る。開発者ツールを有効にすると `Cannot find module 'internal/modules/esm/loader'` または `globalThis.fetch is an accessor and cannot be observed safely` が出る |
| 13 | `@deepseek-ai/node-addon-system`（ローカルコンパイル） | `flock` に android-arm64 のプリビルド成果物がなく、Agent がターンごとに `flock is not supported on android-arm64` を報告する |
| 14 | `dsh-attachment-local`（動的検出） | 添付ディレクトリの fsync が権限の範囲を超えてしまい、画像を貼っただけで `prompt rejected (session/agent-busy)` が出る |
| 15 | `dsh-attachment-local`（動的検出） | Android の f2fs はハードリンクを許可しないため、添付の保存時に `link()` が `EACCES` になり、画像を貼ると `Unable to persist attachment.` が出る |
| 16 | `dsh-client-connection`（動的検出） | Android で `dsh web` がブラウザを自動で開くと、Chrome がトップレベルのナビゲーションに `Sec-Fetch-Site: cross-site` を付けるため、ログイン後に 403 `forbidden` で止まる |
| 17 | `dsh-web-app/cua.patch.yml` | CUA の構成がプラットフォーム式で macOS / Windows に限定されており、Android には入口がない。Android でも有効にして cua-android を組み込む |
| 18 | `@deepseek-ai/dsh-cua-android`（自前の Provider） | 公式 CUA には Android 用の Provider がなく、画面を読むこともタップすることもできない（`installCua` インターフェース経由で組み込み、ADB 駆動） |
| 19 | `@vscode/ripgrep`（動的検出） | `@vscode/ripgrep` は `android-arm64` のプラットフォームパッケージを見つけられず、`glob` / `grep` とワークスペース検索が使えない（Termux の `rg` にフォールバック、`pkg install ripgrep` が必要） |
| 20 | `dsh-office-kit`（設定） | Android にはネイティブの LibreOffice エンジンがない。フォントディレクトリを指定しないと PDF 変換 / プレビューが `No usable fonts` で失敗する（WASM エンジン + `/system/fonts` に変更） |
| 21 | `dsh-experimental-voice-input-bundle`（設定） | Android には sherpa-onnx のプラットフォームパッケージがなく、ローカル SenseVoice は読み込みで失敗する。Android ではローカル Provider を無効にし、オンライン ASR を残す |
| 22 | `~/.dsh/profiles/web/cordis.patch.yml`（設定） | `ui-sidebar-browser` は Desktop 専用（web では既定で無効）。公式に web の opt-in が可能なので有効にする |
| 23 | `pwsh`（確認のみ、ファイルは変更しない） | PowerShell は Windows の既定シェル（`platform !== 'win32'` でゲート）。オプション範囲で pwsh を入れますが、既定は bash のままです（ctx.shell を共有するため二者択一） |

- 1、2 番目の項目は、DeepSeek Harness をインストールする前のパッチです。`install` の環境準備段階で `~/.gyp/include.gypi` と `~/.npmrc` を書き込むため、これらがないと `node-pty` がコンパイルできず、npm もパッケージを取得できません。
- 3〜23 番目の項目は、DeepSeek Harness をインストールした後のパッチです。このうち 3、8、9、11、12、13、14、15、16、17、19、20、21、22 番目は既存のファイルを変更するパッチです。
- 変更前の元ファイルは `~/dsh-patch-backups/[YYYYmmdd-HHMMSS]/` にまとめてバックアップされます（`lib/` は DeepSeek Harness パッケージ内、`home/` はホームディレクトリ、`abs/` はその他の絶対パスに対応）。1 つのスナップショット内では同じファイルは最初の 1 件だけが保持され、スナップショットには `MANIFEST.txt`（日時、DeepSeek Harness バージョン、取得元のパス、サイズ、sha256）が付属します。

## スクリプトの特長

- **冪等**：何度でも実行でき、適用済みのパッチは自動でスキップされ、二重に変更されることはありません。
- **自動バックアップ**：パッチ適用前に元ファイルを `~/dsh-patch-backups/[YYYYmmdd-HHMMSS]/` にまとめてバックアップし、1 つのスナップショット内では同じファイルは最初の 1 件だけが保持されます。`restore [YYYYmmdd-HHMMSS]` でスナップショット全体をロールバックでき、`--only=[文字列]` を付けると相対パスにその文字列を含むファイルだけをロールバックします（例：`--only=index.js`）。ロールバックの前には現在のファイルを新しいスナップショットとして保存するため、ロールバック自体を元に戻すこともできます。何も変更しなかった場合は空のスナップショットを残しません。
- **パッケージ分割耐性**：パッケージレベルのパッチは「コードの特徴的な文字列」で対象ファイルを特定し、`lib/index.js` を決め打ちしません。DeepSeek Harness はコードを `lib/runner-launch-<hash>.js` のようなハッシュ名のファイルに分割します（hash はリリースごとに変わります）ため、パスの決め打ちは必ず失敗します。
- **パッケージ未インストール時に誤検出しない**：該当するパッケージがインストールされていない場合は `[SKIP]` と出力し、失敗として数えません。
- **セルフチェック**：実行後に `[OK]/[FAIL]` の一覧を出力し、すべての項目が通って初めて成功とみなします（依存関係が欠けている項目は `[SKIP]` と表示され、カウントされません）。sed による変更はさらに grep で再確認し、期待どおりでなければ直ちに `[FAIL]` を報告します。
- **インストール中は機密情報に触れない**：インストールとパッチ適用のいずれも、API Key、セッション履歴、認証情報ファイルを変更しません。ただしバックアップとアンインストールは例外です：`backup 2` は `.credentials.yaml` を `settings.tar.gz` に含め、`uninstall 5` は `.credentials.yaml` を削除し、`uninstall 7` は `sessions` / `attachments` / `storages` を削除します。
- **ネイティブ拡張のローカルコンパイル**：`flock` は Termux 上で `clang` を使ってその場でコンパイルします（`nodejs` パッケージに同梱される `node_api.h` だけで足ります）。node-gyp に依存せず、プリビルド成果物をネットワークからダウンロードする必要もありません。
- **パスの自動調整**：`PREFIX` / `HOME` は検証してから採用します（空でないこと、絶対パスであること、`.../com.termux/files/usr` の形であること、`$PREFIX/bin/bash` が実際に実行可能であること）。いずれかの条件を満たさない場合は公式のデフォルトパスにフォールバックします。生成される wrapper と `cordis.patch.yml` も実際のパスに合わせて注入されます。
- **Termux 外でも診断可能**：Termux の中で実行していない場合でも、`help` / `status` / `doctor` / `channels` は通常どおり使え、ファイル書き込み系のコマンドはエラーを出してすぐ終了します。
- **範囲を明示、デフォルトなし**：`backup` / `uninstall` の各範囲は対等で、引数なしでは範囲を一覧表示するだけです。`--yes` でもデータ破棄の確認は省略できません（セッションデータの削除には `PURGE` の手入力が必要です）。
- **公式のデータディレクトリに追従**：`status`、7 番目のパッチ、`backup`、`uninstall` はいずれも `${DSH_HOME:-~/.dsh}` でデータディレクトリを解決し、`~/.dsh` を決め打ちしません。
- **オプション依存関係は別スコープ**：17〜20・23 番目の項目の付帯コンポーネント（adb / ADBKeyboard / ripgrep / poppler / Python Office パッケージ / WASM エンジン / pwsh）は「オプション」にまとめてあり、`patch` / `install` / `all` では一度だけ尋ねます（既定は入れない）。入れるには `patch 2` を使います。入れなくても必須機能は普通に使えます。

## 原理の概要

DSH は基本的に Linux デスクトップ向けに設計されており、Android 上では主に 7 種類の不適合があります：

1. **ファイルシステム**：Android の f2fs は `link()` を拒否します（`EACCES` を返します）。しかも添付を保存する主要な経路は、まさに「一時ファイル --link--> 正式なファイル」です。スクリプトは二段構えで対処します。preload で `fs.link` / `fs.promises.link` をフックし、CommonJS 側の呼び出し向けにフォールバックを用意します（失敗時は `copyFile` でコピーし、元のファイルは残します）。加えて `dsh-attachment-local` では 2 か所の `link()` を `linkOrCopy()` に置き換え、ハードリンクに失敗したら `copyFile` でコピーします（15 番目の項目）——ESM の `import { link }` は組み込みモジュールの元の関数を取得するため、preload ではフックできません。
2. **サンドボックス**：公式の bwrap/Landlock バックエンドは Linux カーネルの機能に依存していますが、Android カーネルはそれを提供しません。スクリプトは proot でパスレベルの代替を行います（`runnerCommand` インジェクション）。
3. **パス**：`/bin/bash` や `/tmp` などの Linux 標準パスは Termux には存在しないため、スクリプトは一律に `$PREFIX` 下の実際のパスに変更します。マルチユーザー環境やデフォルト以外のインストール位置では `$PREFIX` は `/data/data/com.termux/files/usr` と等しくないため、スクリプトは `PREFIX` / `HOME` を検証してから採用し、検証に通らない場合のみデフォルト値にフォールバックします。
4. **ネイティブ依存**：sharp には android-arm64 向けの公式プリビルドバイナリがないため、スクリプトは同バージョンの WASM 版で代替します。
5. **ブラウザ認証**：`dsh web` がブラウザを自動で開くとき、ブラウザはこの遷移を外部アプリからのナビゲーションとして扱います。
    - v0.2.x ではログイン cookie に `SameSite=Strict` が付いており、外部アプリから始まったナビゲーションではこの cookie が送られないため、`dsh web` がブラウザを開いた後に認証を完了できません。そこでスクリプトはこれを `Lax` に変更し、トップレベルのナビゲーションでも cookie が送られるようにしています。
    - v0.3.0 以降ではこの cookie の処理が `dsh-client-connection` から `dsh-host-authentication-token` に移ったため、スクリプトは両方の場所を確認して変更します。さらに、v0.3.0 以降はリクエスト元の検証も行います：Android が外部 intent（たとえば `am start`）経由でブラウザを開くと、Chrome はトップレベルのナビゲーションに `Sec-Fetch-Site: cross-site` を付け、303 リダイレクト後も `cross-site` のままなので、DeepSeek Harness は 403 `forbidden` を返します。スクリプトは `GET` メソッドのトップレベルのナビゲーション（`Sec-Fetch-Mode: navigate` かつ `Sec-Fetch-Dest: document`）だけを許可し、それ以外のクロスサイト fetch、WebSocket、RPC および `GET` 以外のナビゲーションは引き続き拒否します。許可されたリクエストも、その後 `Origin` の同一オリジンチェックを通ります。
6. **ネイティブ拡張**：DeepSeek Harness の一部機能は Node のネイティブアドオンに依存しており、公式はデスクトッププラットフォーム向けのプリビルド成果物しか公開していません。スクリプトは「ローカルでコンパイルできるか」で 2 つの道筋に分けます：
    - **コンパイルできるもの**（例：`node-addon-system` の `flock`。パッケージに `src/flock.c` が同梱）：`clang` でその場で `system.node` にコンパイルし、自作の android-arm64 プラットフォームパッケージに入れてプラットフォームガードを外します——本来のネイティブなセマンティクスが保たれ、カーネルレベルのファイルロックが利用できます。
    - **コンパイルできないもの**（例：`node-addon-require-builtin`。ソースコードは非公開）：`--expose-internals` + 純粋な JS 実装で代替します（得られるのは同一の Node 内部モジュールのインスタンスです）。

7. **プラットフォームゲート**：DeepSeek Harness の多くの機能は `process.platform` や profile 名でゲートされています。CUA（`ui-cua` の `platform !== 'darwin' && !== 'win32'`）、ローカル SenseVoice（ランタイムのホワイトリストは darwin / linux / win のみ）、PowerShell（`platform !== 'win32'`）は Android では入口すら存在せず、`ui-sidebar-browser`、テレメトリ、`workspace-dependencies` は `profileContext?.name !== 'desktop'` により Electron のデスクトップシェルでのみ有効になります。スクリプトは公式が用意した余地に沿って処理します。開放できるプラットフォームゲート（CUA、サイドバーのブラウザー）は開放したうえで**公式の契約**に則って接続します —— 18 番目の項目は独自のスマホ操作プラグインを作るのではなく、公式の `installCua()` インターフェースで Android Provider（ADB 駆動）を実装します。プラットフォームパッケージが存在しないもの（SenseVoice）は明示的に無効にしてオンライン ASR へ制御されたフォールバックを行い、公式の既定どおりでよいもの（PowerShell）は実行可能かどうかの確認だけを行います。

## トラブルシューティング

- `pkg install` が `Unable to locate package` を出す：`pkg update` を実行するか、`termux-change-repo` でリポジトリを変更してから再実行してください
- `npm install` で止まる：`~/dsh-install-logs/install-*.log` を確認してください。ダウンロードが遅い場合は、より速いミラーに切り替えてください
- `status` がずっとステージ 2 のまま：`[3]` の中でどの項目が MISS かを確認し、`patch` を単独で再実行して `[FAIL]` の説明を読んでください
- ターミナルパネルが壊れた：`node-pty` のコンパイルに失敗しています。`pkg install clang make python` を実行してから `bash ~/apply-dsh-patches.sh all`（または `install` 後に `patch`）を実行してください
- 画像を貼ると `prompt rejected (session/agent-busy)` が出る：14 番目の項目が効いていません。`dsh-attachment-local/lib/index.js` に `dsh-android-sync-guard` があるか確認してください
- 画像を貼ると `Unable to persist attachment.` が出る：15 番目の項目が効いていません。同じファイルに `dsh-android-link-guard` があるか確認してください
- 「Termux 実行環境が見つかりません」と出る：Termux 以外の場所でファイル書き込み系のコマンドを実行しています。`status` / `help` は引き続き使用できます
- npm 12 で `node-pty` の再構築時に `EALLOWSCRIPTS`：1.6.2 以降を使用してください。`package.json` の `allowScripts` 経由で再構築し、`npm_config_allow_scripts` は渡しません
- ブラウザに `forbidden`（403）と表示される：16 番目の項目が効いていません。あるいは `?token=` を含むリンクをアドレスバーに手動で貼り付けて開いてください
- CUA で `ANDROID_DEVICE_UNAVAILABLE` が出る：認可済みの端末がありません。端末で「USB デバッグを許可」を一度タップするか、`adb connect 127.0.0.1:5555` を実行してからもう一度タップしてください
- CUA で中国語を入力すると `ANDROID_IME_UNAVAILABLE` が出る：ADBKeyboard 入力メソッド（`com.android.adbkeyboard/.AdbIME`）をインストールしてください：`patch 2` が上流からダウンロードして入れます。ASCII のみなら不要です
- ワークスペース検索 / `glob` が `rg` を見つけられない：19 番目の項目が効いていないか、ripgrep が未インストールです（`pkg install ripgrep`）
- ドキュメントの PDF 変換 / プレビューで `No usable fonts` が出る：20 番目の項目が効いていません。`dsh-web-app/cordis.patch.yml` の office-kit に `fontDirectories: ['/system/fonts']` があるか、WASM エンジンと poppler が入っているかを確認してください
- 「開発者ツール」（experimental-inspector）を有効にすると `Cannot find module 'internal/modules/esm/loader'` または `globalThis.fetch is an accessor and cannot be observed safely` が出る：12 番目の項目が効いていません。`patch 1` を再実行してください（12 番目の項目に当該プラグインの worker と fetch 互換パッチが含まれています）

## 本プロジェクトについて

- Android システムとの互換性のため、サンドボックスバックエンドに proot を使うのは**パスレベルの隔離**であり、本来のカーネル隔離ではありません。安全性は公式の bwrap/Landlock より低くなります；proot は `--ro-bind` を無視し、`workspace-write` は workspace 外への書き込みを強制ブロックしません。強制アクセス境界として頼らないでください。
- **自分の端末で信頼できるタスクを実行する**用途に向いています。出所の不明なコードの実行には使わないでください。
- 現時点で開発者は自分の端末でのみ実現可能性を検証しています。問題を見つけた場合は、専門家や AI に相談してください。問題を発見または解決したら、issue での報告を歓迎します。
- プロの開発者ではありません。このパッチを保守する意思のある方は、xingyunMC@outlook.com までご連絡ください。
- 本プロジェクトは DeepSeek 公式とは無関係であり、商用利用も行いません。
- 簡体字中国語版以外の README はすべて AI による翻訳です。表現が不正確だったり、用語が標準的でない箇所があるかもしれません。お気づきの点は issue でお知らせください。

## License

[MIT](./LICENSE)

## 備考
この README は DeepSeek が執筆しました。
