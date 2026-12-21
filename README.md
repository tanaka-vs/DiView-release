# DiView

[Diversion](https://www.diversion.dev/) バージョン管理システム（`dv` CLI）のコミット履歴・変更ファイル・デポのフォルダツリー・個別ファイルの変更履歴を閲覧するためのデスクトップ GUI ビューアーです。

.NET 10 と Avalonia UI で実装されており、Release パブリッシュでは依存 DLL やネイティブライブラリを単一の `DiView.exe` にまとめて配布できます。

## 主な機能

- **リポジトリ / ブランチ選択**
  - 利用可能なリポジトリ一覧の取得・切替
  - ブランチ別の絞り込みおよび「すべてのブランチ」表示
- **デポのフォルダツリー & ファイル一覧（左ペイン：フォルダツリーモード／デフォルト）**
  - ブランチ基準（未選択時はリポジトリのデフォルトブランチ基準）のフォルダツリーを遅延読み込み・キャッシュ付きで表示
  - 右ペインに選択フォルダ内のファイル一覧を表示（ファイル名絞り込み・パスコピー対応）
- **ブランチ構成 & ブランチ履歴（左ペイン：ブランチモード）**
  - コミットの親ブランチ情報（`parent_branches`）と最新コミットからブランチ間の親子分岐構成をツリー表示（Default / Protected / Draft バッジ、キーワード絞り込み対応）
  - 右ペインに選択ブランチの構成詳細（Branch ID、最新コミット、作成者、作成・最終更新日時、分岐元、子ブランチ、説明）と履歴一覧を表示（「このブランチのみ」フィルタ、キーワード検索、+50 件の追加読み込み、フォルダツリー／コミット詳細へのクイック切替対応）
- **コミット履歴ビュー（左ペイン：コミット履歴モード）**
  - コミット一覧のページネーション読み込み（+50 件ずつ追加読み込み）
  - Commit ID・メッセージ・作成者によるリアルタイム絞り込み
  - メッセージ列へのマウスホバーでコミットメッセージ全文をツールチップ表示
- **コミット詳細 & 変更ファイルツリー（右ペイン：コミット履歴モード）**
  - 選択したコミットの詳細情報（Commit ID、作成日時、作成者、ブランチ、親コミット、全文メッセージ）の表示
  - 変更種別（`Added` / `Modified` / `Renamed` / `Deleted`）の色分け表示とパス・種別での絞り込み
  - 追加・変更されたディレクトリの遅延展開表示とパスコピー
- **ファイル履歴ウィンドウ**
  - 変更ファイルツリーまたはデポのファイル一覧でファイルをダブルクリックすると、そのファイルの変更履歴を別ウィンドウで表示
  - 状態・コミット情報・ファイルサイズ・SHA・詳細メッセージの確認、キーワード絞り込み、+50 件の追加読み込みに対応
  - ブランチ参照での取得失敗時はコミット ID への自動フォールバックを実施
- **Diversion サーバー情報表示（ステータスバー）**
  - Diversion のサーバーバージョン、使用中のストレージ容量、ユーザー数をステータスバーに常時表示
  - 複数組織に所属している場合は選択中リポジトリの所属組織に応じて自動切替し、ツールチップで詳細を表示

## 前提条件

- **実行時**
  - Diversion CLI（`dv`）がインストールされており、`PATH` から実行可能であること
  - `dv` CLI で Diversion に認証（ログイン）済みであること
- **開発・ビルド時**
  - [.NET 10 SDK](https://dotnet.microsoft.com/)

## ビルド・実行・テスト

```powershell
# 開発ビルド
dotnet build DiView.sln

# アプリケーション起動
dotnet run --project DiView\DiView.csproj

# ユニットテスト実行
dotnet test DiView.sln
```

## 配布用単一 EXE の作成（Release パブリッシュ）

Release 構成では `PublishSingleFile`・`IncludeNativeLibrariesForSelfExtract`・`EnableCompressionInSingleFile`・`SelfContained`（既定 `win-x64`）が有効化されており、`.pdb` ファイルも出力されません。

```powershell
dotnet publish DiView\DiView.csproj -p:PublishProfile=win-x64
```

出力先 `DiView\bin\Release\net10.0\win-x64\publish\DiView.exe` の 1 ファイルのみで配布・実行できます（.NET ランタイム未導入の Windows x64 環境でも動作します）。

## プロジェクト構成

```text
DiView.sln
├── DiView/                             # Avalonia デスクトップアプリ本体
│   ├── Assets/
│   │   ├── app-icon.svg                # アプリケーションアイコン（ベクター元データ）
│   │   └── app-icon.ico                # マルチサイズアイコン
│   ├── Properties/PublishProfiles/
│   │   └── win-x64.pubxml              # Windows x64 単一 EXE 発行プロファイル
│   ├── Models/
│   │   └── DiversionModels.cs          # リポジトリ・ブランチ・コミット・変更ファイル等のモデル
│   ├── Services/
│   │   ├── IDvCliRunner.cs / DvCliRunner.cs
│   │   │                               # `dv api <path>` プロセス実行ラッパー
│   │   └── IDiversionApiService.cs / DiversionApiService.cs
│   │                                   # Diversion API 呼び出しと JSON マッピング
│   ├── ViewModels/
│   │   ├── MainWindowViewModel.cs      # メイン画面の状態管理・モード切替・キャッシュ
│   │   ├── BranchTreeNodeViewModel.cs  # ブランチ構成ツリーノードと親子関係ビルダー
│   │   ├── ChangedFileTreeNodeViewModel.cs
│   │   │                               # コミット変更ファイルツリーノード
│   │   ├── DepotFolderNodeViewModel.cs # デポフォルダツリーノード（遅延展開）
│   │   └── FileHistoryViewModel.cs     # ファイル履歴ウィンドウの ViewModel
│   ├── Views/
│   │   ├── MainWindow.axaml(.cs)       # メインウィンドウ
│   │   └── FileHistoryWindow.axaml(.cs)# ファイル履歴ウィンドウ
│   └── Converters/
│       └── ChangeKindConverters.cs     # 変更種別表示用コンバーター
└── DiView.Tests/                       # xUnit ユニットテストプロジェクト
    ├── DiversionApiServiceTests.cs     # API レスポンスのパース・エンドポイント検証
    ├── MainWindowViewModelTests.cs     # メイン画面・フォルダツリー・フィルタの検証
    └── FileHistoryViewModelTests.cs    # ファイル履歴・フォールバック・ページング検証
```

## 使用している Diversion API

本アプリは `dv api <endpoint>` を通じて以下のエンドポイントを呼び出します。

| エンドポイント | 用途 |
| --- | --- |
| `GET /repos` | リポジトリ一覧の取得 |
| `GET /repos/{repo_id}/branches` | ブランチ一覧の取得 |
| `GET /repos/{repo_id}/commits` | コミット履歴の取得（`limit` / `skip` / `ref_ids`） |
| `GET /repos/{repo_id}/compare` | コミット間の変更ファイル一覧の取得 |
| `GET /repos/{repo_id}/trees/{commit_id}` | 指定ディレクトリ配下のエントリ一覧取得（遅延展開・フォルダツリー用） |
| `GET /repos/{repo_id}/files/history/{ref_id}/{path}` | 個別ファイルの変更履歴取得 |
| `GET /organizations` | 所属組織一覧および使用中ストレージ容量の取得 |
| `GET /organizations/{org_id}/members?limit=1` | 組織のユーザー数（`total`）の取得 |
| `GET /debug/isalive` | レスポンスヘッダー `x-dv-server-version` からのサーバーバージョン取得 |

## 技術スタック

- **ランタイム / 言語**: .NET 10 / C#（Nullable 有効）
- **UI フレームワーク**: Avalonia UI 11.2.5（Fluent テーマ、`Avalonia.Controls.DataGrid`、Compiled Bindings）
- **MVVM**: CommunityToolkit.Mvvm 8.4.0
- **テスト**: xUnit 2.9.3 / Microsoft.NET.Test.Sdk 17.13.0
