# AI駆動開発 デモ環境

Ollama + Qwen2.5-Coder を AWS EC2 (g5.2xlarge) 上にセルフホストするデモ環境です。  

AWS 側の環境は CloudFormation を実行するだけで完結します。  
ネットワークも以下の通り意図的に最低限にしています。  
・パブリックサブネットに配置することで NAT Gateway（NATインスタンス）の費用を節約  
・セキュリティグループのインバウンドルールは一切なし（Session Manager 経由で EC2 に接続するため穴あけ不要）  

---

## 構成概要

```
ローカルPC                          AWS Cloud (us-east-1)
┌─────────────────────┐            ┌─────────────────────────────────────┐
│ VS Code + Continue  │            │  VPC  10.0.0.0/16                   │
│  (:11434 経由)      │──────────▶│  ┌─────────────────────────────┐    │
│                     │ Port Fwd   │  │ EC2  g5.2xlarge              │    │
│ ブラウザ            │            │  │  Ollama          :11434      │    │
│  (:8080 経由)       │──────────▶│  │  Open WebUI      :8080       │    │
│                     │ Port Fwd   │  │  Qwen2.5-Coder 32B (Q4)     │    │
│ AWS CLI             │            │  │  NVIDIA A10G  24GB VRAM      │    │
│  SSM Plugin         │──────────▶│  │  SSM Agent                   │    │
└─────────────────────┘ SSM Session│  └─────────────────────────────┘    │
                                   └─────────────────────────────────────┘
```

---

## このドキュメントで登場する置き換え箇所

コマンド例に含まれる以下の値は、**ご自身の環境に合わせて置き換えてください。**

| 表記 | 意味 | 例 |
|---|---|---|
| `{プロファイル名}` | AWS CLI のプロファイル名。`aws configure --profile` で設定した任意の名前 | `ABCpj`、`DEFpj` など |
| `{インスタンスID}` | EC2 インスタンスの ID。デプロイ後に取得する | `i-0abc1234def56789a` |
| `{あなたの名前}` | リソースの Owner タグに設定する名前 | `ichiro` |

---

## 前提条件

ローカルPCに以下がインストール・設定済みであること。

- AWS CLI v2
- AWS SSM Session Manager Plugin
- VS Code + Continue 拡張機能 (v1.2 以降)
- 対象 AWS アカウントで `Running On-Demand G and VT instances` のvCPUクォータが **8以上** に設定済み

### Session Manager Plugin インストール（未導入の場合）

**Mac:**
```bash
brew install --cask session-manager-plugin
```

**Windows (コマンドプロンプト):**
```cmd
msiexec /i https://s3.amazonaws.com/session-manager-downloads/plugin/latest/windows/SessionManagerPluginSetup.exe
```

インストール後、コマンドプロンプトを再起動して以下で確認してください。

```cmd
session-manager-plugin --version
```

---

## 事前準備

### 1. AWS CLI v2 のインストール

AWS CLI は AWS をコマンドラインから操作するためのツールです。

**Windows:**

1. 以下の URL からインストーラーをダウンロードして実行します。  
   https://awscli.amazonaws.com/AWSCLIV2.msi

2. インストール後、コマンドプロンプトを再起動してバージョンを確認します。

```cmd
aws --version
```

`aws-cli/2.x.x` と表示されれば OK です。

**Mac:**

```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

---

### 2. AWS CLI の認証設定

AWS CLI から AWS アカウントを操作するための認証情報を設定します。

#### アクセスキーの取得

1. AWS マネジメントコンソール（ https://console.aws.amazon.com ）にログインします。
2. 右上のアカウント名をクリック → **「セキュリティ認証情報」** を選択します。
3. **「アクセスキー」** セクションまでスクロール → **「アクセスキーを作成」** をクリックします。
4. 用途で **「コマンドラインインターフェイス (CLI)」** を選択して次へ進みます。
5. **アクセスキー ID** と **シークレットアクセスキー** が表示されます。  
   **この画面を閉じるとシークレットアクセスキーは二度と表示されません。** 必ず控えてください。

#### プロファイルの設定

プロファイルとは、**複数の AWS アカウントや認証情報を名前で使い分けるための仕組み**です。  
`--profile {プロファイル名}` で使い分けます。プロファイル名は任意の英数字で自由に決めてください。

```cmd
aws configure --profile {プロファイル名}
```

例（プロファイル名を `ABCpj` にする場合）:

```cmd
aws configure --profile ABCpj
```

以下の順番で入力を求められます。

```
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE         ← アクセスキー ID を入力
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG    ← シークレットアクセスキーを入力
Default region name [None]: us-east-1                   ← リージョンを入力
Default output format [None]: json                      ← そのまま Enter
```

設定後、以下で認証が通るか確認します。

```cmd
aws sts get-caller-identity --profile {プロファイル名}
```

以下のようにアカウント情報が表示されれば設定完了です。

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-name"
}
```

---

### 3. vCPU クォータの引き上げ申請

AWS の新規アカウントでは GPU インスタンス (g5系) の起動数がデフォルトで **0** に設定されています。  
デプロイ前に以下の手順でクォータの引き上げを申請してください。  
**申請から承認まで数時間〜1 営業日かかります。デプロイ前日までに申請しておくことを推奨します。**

#### 申請手順

1. AWS マネジメントコンソールで **「Service Quotas」** を開きます。  
   ※ 画面上部の検索バーに「Service Quotas」と入力すると見つかります。

2. 左メニューの **「AWS のサービス」** をクリックします。

3. 検索バーに **「Amazon EC2」** と入力して選択します。

4. クォータの一覧が表示されたら、検索バーに **「Running On-Demand G and VT instances」** と入力します。

5. 該当するクォータをクリックします。

6. 右上の **「クォータの引き上げをリクエスト」** をクリックします。

7. **「クォータ値を増やす」** に **`8`** を入力して（g5.2xlarge は vCPU が 8 個）、**「リクエスト」** をクリックします。

8. 申請ステータスは以下のコマンドで確認できます。

```cmd
aws service-quotas list-requested-quota-increases-by-service ^
  --service-code ec2 ^
  --region us-east-1 ^
  --output table ^
  --profile {プロファイル名}
```

`Status` が `APPROVED` になったらデプロイ可能です。

---

## デプロイ手順

### 1. スタックの作成

`llm-demo_cfn.yaml` が置いてあるフォルダでコマンドプロンプトを開いて実行します。

```cmd
aws cloudformation deploy ^
  --template-file llm-demo_cfn.yaml ^
  --stack-name llm-demo ^
  --parameter-overrides ^
    PjName=llm-demo ^
    Owner={あなたの名前} ^
    InstanceType=g5.2xlarge ^
    AvailabilityZone=us-east-1a ^
  --capabilities CAPABILITY_NAMED_IAM ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

> **注意:** g5 インスタンスの在庫は AZ（アベイラビリティゾーン）によって異なります。  
> AZ とは同一リージョン内の物理的に独立したデータセンターのことです。  
> `us-east-1a` で `InsufficientInstanceCapacity` エラーが出た場合は `us-east-1b` や `us-east-1c` に変更して再試行してください。  
> その際はスタックを一度削除してから再デプロイする必要があります（後述「スタックの削除」参照）。

### 2. インスタンス ID の取得

デプロイ完了後、以降の操作で必要になるインスタンス ID を取得します。

```cmd
aws cloudformation describe-stacks ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --query "Stacks[0].Outputs[?OutputKey=='EC2InstanceId'].OutputValue" ^
  --output text ^
  --profile {プロファイル名}
```

`i-0abc1234def56789a` のような形式の値が返ってきます。以降の手順の `{インスタンスID}` に使用してください。

### 3. UserData の完了確認

スタック作成完了後、EC2 上でモデルのダウンロード（Qwen2.5-Coder 32B 約 20GB）が自動で始まります。  
完了まで **20〜40 分** かかります。以下で進捗を確認してください。

```cmd
rem Session Manager でインスタンスに接続（ブラウザなしでEC2内部に入れる）
aws ssm start-session ^
  --target {インスタンスID} ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

接続後にインスタンス内で実行:

```bash
sudo tail -f /var/log/userdata.log
```

以下が表示されたらセットアップ完了です。`Ctrl + C` でログ監視を終了し、`exit` で接続を切ります。

```
===== UserData completed: ... =====
Ollama API : http://localhost:11434
Open WebUI : http://localhost:8080
Models     : qwen2.5-coder:32b, qwen2.5-coder:14b
```

---

## 利用方法

### ポートフォワードの開始

EC2 上の Ollama や Open WebUI はインターネットに公開されていません。  
**Session Manager のポートフォワード機能**を使って、ローカルPC の `localhost` に転送します。

**ターミナルを 2 つ開いて、それぞれ以下を実行してください。**  
接続中は `Waiting for connections...` と表示されたままになります。切断するまでそのままにしておきます。

**Open WebUI 用（ブラウザアクセス）:**
```cmd
aws ssm start-session ^
  --target {インスタンスID} ^
  --document-name AWS-StartPortForwardingSession ^
  --parameters "{\"portNumber\":[\"8080\"],\"localPortNumber\":[\"8080\"]}" ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

**Ollama API 用（VS Code + Continue）:**
```cmd
aws ssm start-session ^
  --target {インスタンスID} ^
  --document-name AWS-StartPortForwardingSession ^
  --parameters "{\"portNumber\":[\"11434\"],\"localPortNumber\":[\"11434\"]}" ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

### Open WebUI でチャット

ブラウザで `http://localhost:8080` を開きます。  
初回はアカウント作成が必要です（ローカル認証のみ・外部連携なし）。

モデル選択で `qwen2.5-coder:32b` を選択してください。  
**初回のモデルロードには 4〜5 分かかります。** 2 回目以降はすぐに応答します。

### VS Code + Continue で利用

#### ① Continue の設定ファイルを配置

`%USERPROFILE%\.continue\config.yaml` を以下の内容で作成・更新してください。  
（`%USERPROFILE%` は `C:\Users\あなたのユーザー名` に相当します）

```yaml
name: Local Assistant
version: 1.0.0
schema: v1

models:
  - name: Qwen2.5-Coder 32B
    provider: ollama
    model: qwen2.5-coder:32b
    apiBase: http://localhost:11434/
    contextLength: 16384
    roles:
      - chat
      - edit

  - name: Qwen2.5-Coder 14B
    provider: ollama
    model: qwen2.5-coder:14b
    apiBase: http://localhost:11434/
    roles:
      - autocomplete
```

> **注意:** ローカルに Ollama がインストールされている場合、ポート 11434 が競合します。  
> 以下でローカルの Ollama を停止してから接続してください。
>
> ```cmd
> taskkill /IM ollama.exe /F
> ```

#### ② VS Code を再読み込み

```
Ctrl + Shift + P → Developer: Reload Window
```

Continue のサイドバーにモデルが表示されれば接続成功です。

#### ③ プロジェクトルールの設定（任意）

プロジェクトフォルダに `.continue/rules.md` を置くと、そのプロジェクトでの会話に自動でルールが適用されます。  
毎回「このプロジェクトは Java 21 で...」と説明する手間が省けます。

```
your-project/
├── .continue/
│   ├── config.yaml   ← プロジェクト固有のモデル設定（任意）
│   └── rules.md      ← プロジェクトルール・前提定義
├── src/
└── ...
```

`rules.md` の記載例:

```markdown
# プロジェクト概要
Java 21、Spring Boot 3、PostgreSQL で構築した Web アプリケーション。

# コーディング規約
- 全関数に Javadoc を記述する
- コメントは日本語で記述
- テストなしのコミット禁止

# 回答言語
常に日本語で回答すること。
```

#### ④ チャットを開く

`Ctrl + Shift + L` で Continue のチャットを開きます。  
モデルに `Qwen2.5-Coder 32B` が表示されていれば接続成功です。

---

## インスタンスの停止・起動

**使い終わったら必ず停止してください（約 210 円/時間）。**  
停止中は EC2 の料金はかかりません（EBS のストレージ費用のみ、約 1.5 円/時間）。

```cmd
rem 停止
aws ec2 stop-instances ^
  --instance-ids {インスタンスID} ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

```cmd
rem 翌日以降の利用時に起動
aws ec2 start-instances ^
  --instance-ids {インスタンスID} ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

> モデルデータは EBS (gp3 100GB) に保存されるため、停止してもデータは消えません。  
> **終了 (terminate)** するとデータも削除されます。停止と終了は別の操作です。

---

## スタックの削除

環境が不要になった場合は以下で全リソースを削除します。  
EC2・VPC・IAMロールなど、このテンプレートで作成したすべてのリソースが削除されます。

```cmd
aws cloudformation delete-stack ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {プロファイル名}

aws cloudformation wait stack-delete-complete ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

---

## トラブルシューティング

### モデルが返答しない

初回ロードに時間がかかっています。Open WebUI の場合は 5 分程度待ってください。  
EC2 内で以下を実行して Ollama のログを確認できます。

```bash
sudo journalctl -u ollama -n 30
```

### `InsufficientInstanceCapacity` エラー

AZ の在庫切れです。スタックを削除してから `AvailabilityZone` パラメータを別の AZ に変更して再デプロイしてください。  
東京リージョン (ap-northeast-1) で在庫がない場合は `us-east-1` を試してください。

**スタック削除コマンド:**

```cmd
aws cloudformation delete-stack ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {プロファイル名}

aws cloudformation wait stack-delete-complete ^
  --stack-name llm-demo ^
  --region us-east-1 ^
  --profile {プロファイル名}
```

### `vCPU limit of 0` エラー

GPU インスタンスの起動数がクォータで制限されています。  
**「事前準備 > 3. vCPU クォータの引き上げ申請」** の手順に従って申請してください。  
申請後、承認まで数時間〜1 営業日かかります。

### ローカルの Ollama と競合する

ローカル PC に Ollama がインストールされていると、ポート 11434 が競合してポートフォワードが正しく機能しません。

```cmd
rem ポート 11434 を使っているプロセスを確認
netstat -ano | findstr :11434

rem 表示された PID を強制終了（PID 12345 の場合）
taskkill /PID 12345 /F
```

### `No models configured` (Continue)

`config.yaml` の `name` と `version` フィールドが必須です（Continue v1.2 以降）。  
上記「VS Code + Continue で利用」の設定例を参照してください。  
また `config.json` と `config.yaml` が両方存在すると `config.json` が優先されます。不要な方を削除してください。

---

## CloudFormation パラメータ一覧

| パラメータ | デフォルト値 | 説明 |
|---|---|---|
| `PjName` | `llm-demo` | リソース名のプレフィックス |
| `Owner` | `your-name` | 各リソースの Owner タグ値。識別用の任意の名前を指定 |
| `InstanceType` | `g5.2xlarge` | EC2 インスタンスタイプ |
| `AmiId` | SSM 自動解決 | Deep Learning AMI (Ubuntu 22.04)。変更不要 |
| `VpcCidr` | `10.0.0.0/16` | VPC の CIDR ブロック |
| `PublicSubnetCidr` | `10.0.1.0/24` | パブリックサブネットの CIDR ブロック |
| `AvailabilityZone` | `ap-northeast-1a` | EC2 を起動する AZ。在庫不足時は変更して再デプロイ |
| `VolumeSize` | `100` | EBS ボリュームサイズ (GB)。モデルデータ含め 100GB で十分 |

---

## インストール済みコンポーネント

| コンポーネント | バージョン | 用途 |
|---|---|---|
| Ollama | 最新版 | LLM サーバー（モデルの管理・推論） |
| Qwen2.5-Coder 32B | Q4_K_M (~19GB) | メインモデル（コーディング支援） |
| Qwen2.5-Coder 14B | Q4_K_M (~9GB) | Tab 補完用サブモデル（高速応答） |
| Open WebUI | 最新版 | ブラウザ UI（チャット画面） |
| NVIDIA Container Toolkit | 最新版 | Docker から GPU を利用するためのツール |
| Docker | 最新版 | Open WebUI のコンテナ実行 |