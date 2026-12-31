# Whiskey App Infrastructure

AWS CDK (TypeScript) を使用したウィスキーアプリケーションのインフラストラクチャ定義です。

## 📋 概要

このインフラストラクチャは以下のAWSリソースを構築します：

### 🏗️ 構築されるリソース

- **Lambda**: whiskeys-search/list、drink-logs、drink-log-analyze、drink-log-places、drink-log-reconciler（VPC 外実行、VPC なし）
- **Cognito**: ユーザープール + アプリクライアント（Google OAuth）
- **S3**:
  - テイスティング記録の画像バケット（presigned URL、`tmp/` は2日ライフサイクル、CORS 設定済み）
  - Nuxt.js SPA 用 Web ホスティングバケット
- **CloudFront**: SPA 配信用 CDN（ResponseHeadersPolicy / HSTS）
- **DynamoDB**:
  - `WhiskeySearch`（GSI: NameEnIndex/NameJaIndex）
  - `DrinkLogs`（GSI: UserDatetimeIndex）
  - `AppState`（濫用/コスト防御の原子カウンタ、PK `pk`、TTL）
- **Bedrock**: 銘柄/飲み方判別（Nova Lite 既定、APAC 域内固定プロファイル）
- **IAM**: 関数ごとの最小権限ロール、GitHub Actions 用 OIDC ロール（`WhiskeyGithubOidc`、`WhiskeyGithubDeploy-<Env>`。保護スタック）
- **Secrets Manager**: アプリ機密（`whiskey-app-secrets`）+ Places キー（`whiskey-places-{env}`）

### 🌍 環境

- **dev**: 開発環境（コスト最適化）
- **prod**: 本番環境（高可用性、データ保持）

## 🚀 セットアップ

### 前提条件

- Node.js 18+
- AWS CLI
- AWS アカウントと適切な権限

### 1. 依存関係のインストール

```bash
cd infra
npm install
```

### 2. AWS認証設定

```bash
aws configure
# または
export AWS_PROFILE=your-profile
```

### 3. CDK Bootstrap（初回のみ）

```bash
npx cdk bootstrap
```

## 🔧 デプロイ（deploy.sh ランブック）

`deploy.sh` は **アカウント検証付き**（`sts get-caller-identity` の Account が
`environments.ts` の期待値と一致しないと中断）。**必ず対象（target）を明示**する。
生の `npx cdk deploy` はガードを迂回するため使わない。

```
Usage: ./scripts/deploy.sh <dev|prd> <target> [target ...] [options]
targets: --dns --oidc --cert --base --notifications --observability --ci-roles --frontend
options: --diff --diff-only --no-confirm --destroy
         -c KEY=VALUE, --context KEY=VALUE（複数回指定可、env は上書き不可）
```

| target | スタック / 動作 |
|--------|----------------|
| `--dns` | `WhiskeyDns`（環境ごとの HostedZone。prd = apex `whiskeybar.site` + dev への委任ロール `WhiskeyDnsDelegationRole`、dev = 子ゾーン `dev.whiskeybar.site` + apex への NS 委任。RETAIN + termination protection） |
| `--oidc` | `WhiskeyGithubOidc`（GitHub Actions ロール、保護スタック） |
| `--cert` | `WhiskeyCertificate-<Env>`（us-east-1 証明書） |
| `--base` | `WhiskeyApp-<Env>`（テーブル・Lambda・API GW・Cognito・S3・CloudFront） |
| `--notifications` | `WhiskeyNotifications`(us-east-1 Budgets) + `-Tokyo`(アラーム用トピック)。SSM `/whiskey/notifications/email` を両リージョンに要求 |
| `--observability` | `WhiskeyObservability-<Env>`（S3/リコンサイラなどのアラーム。dev では費用を抑えるため作らない。**base + notifications-Tokyo の後**にデプロイ） |
| `--frontend` | スタック出力 → `.env` 生成 → `generate` → `s3 sync --delete` → CloudFront invalidation |
| `--ci-roles` | `WhiskeyGithubDeploy-<Env>`（`cdk-deploy.yml` 用の plan / deploy ロール。dev・prd とも可、termination protection、`--destroy` 不可。ワークフローの認証情報では適用できない） |

`DEPLOY_CREDENTIALS=env` を付けると `--profile` を外し、環境変数の認証情報（GitHub Actions の OIDC）を使う。
アカウント検証はそのまま行う。このモードでは `cdk bootstrap` を実行せず、bootstrap の版が足りなければ失敗する。
`--diff-only` は `cdk diff --method template` になり、lookup ロールだけで済む読み取り専用の比較になる。
手元で使うことは想定していない。

### 初回構築の順序（dev）
```bash
cd infra
AWS_PROFILE=dev bash scripts/deploy.sh dev --dns          # ① NS を出力 → レジストラ更新（ユーザー作業）
AWS_PROFILE=dev bash scripts/deploy.sh dev --oidc         # ② GitHub OIDC ロール
AWS_PROFILE=dev bash scripts/deploy.sh dev --cert         # ③ 証明書（DNS 伝播後）
AWS_PROFILE=dev bash scripts/deploy.sh dev --base         # ④ アプリ本体
AWS_PROFILE=dev bash scripts/deploy.sh dev --notifications # ⑤ 通知（SSM email 必要）
AWS_PROFILE=dev bash scripts/deploy.sh dev --observability # ⑥ アラーム
AWS_PROFILE=dev bash scripts/deploy.sh dev --frontend      # ⑦ フロント
```

### 通常運用
```bash
AWS_PROFILE=dev bash scripts/deploy.sh dev --base --diff-only  # 無変更ドライラン
AWS_PROFILE=dev bash scripts/deploy.sh dev --base --observability --no-confirm
AWS_PROFILE=dev bash scripts/deploy.sh dev --frontend          # フロントだけ更新
```

### 段階投入フラグ

`-c KEY=VALUE` / `--context KEY=VALUE` は複数回指定でき、次の context フラグについて
`infra/config/environments.ts` の既定値を CLI から一時的に上書きする。環境は第1引数が正典なので、
`-c env=...` は拒否される。

- `enableCustomDomain`: カスタムドメイン + 証明書
- `enableZoneDelegation`: dev 子ゾーンの apex への NS 委任（既定値 `true`）
- `enableGoogleAuth`: Google IdP + クライアントの provider 参照
- `createOidcProvider`: OIDC プロバイダを新規作成するか import するか

通常運用の既定値は `environments.ts` に永続化する。CLI context は DNS 移行のような段階投入に限り、
次の通常デプロイでは指定を外すこと。

> **絶対に destroy しない**: `WhiskeyDns` / `WhiskeyGithubOidc`（deploy.sh も拒否）。
> ゾーン/OIDC が消えると DNS 委任と CI 認証が即停止する。DNS とアプリスタックは
> dev/prd とも運用スコープ内（GitHub OIDC は dev アカウントの singleton）。

### DNS ゾーン所有の移行手順（apex を prd へ）

prd apex ゾーンは 2026-07-26 にデプロイ済み。以下の順序を崩さないこと。

1. prd の `--dns` をデプロイし、apex ゾーンと委任ロールを作る。
   **完了済み**: `whiskeybar.site` / `Z06424363NJD2XHZPOF0J`。
   この時点ではレジストラ（お名前.com）の NS はまだ切り替えない。
2. dev の `WhiskeyApp-Dev` が `WhiskeyDns` の HostedZone export を import しているため、
   ゾーン置換より先に import を外す。
   `bash scripts/deploy.sh dev --base -c enableCustomDomain=false` を実行する。
   `enableCustomDomain=false` では `WhiskeyCertificate-Dev` が**アプリから消える**ため、
   ここで `--cert` を指定するとスタック不在で失敗する。`--base` のみを指定すること。
   既存の `WhiskeyCertificate-Dev` は CloudFormation 上に孤児として残り、手順5で更新される。
   この間 `dev.whiskeybar.site` / `api.dev.whiskeybar.site` は**停止する**。
3. `bash scripts/deploy.sh dev --dns` を実行し、旧 apex ゾーンを子ゾーン
   `dev.whiskeybar.site` に置換する。旧 apex ゾーンは `RemovalPolicy.RETAIN` により
   dev アカウントに孤児として残り、レジストラがまだ指しているため権威であり続ける。
4. **旧 apex ゾーン `Z08969091QY06OFQT6YRF` に手動で `dev.whiskeybar.site` の NS
   レコードを追加**し、手順3で作られた子ゾーンの NS 4本を指す。これにより旧 apex が
   権威のまま dev の解決先だけが子ゾーンへ移り、次の ACM 検証が公開 DNS から見える。
   **この手順を飛ばすと ACM 検証が永久に完了せず、CloudFormation がタイムアウトする。**
5. `bash scripts/deploy.sh dev --cert --base` を実行する。context フラグなしなので
   カスタムドメインが再有効化され、証明書と A レコードが子ゾーンに作り直される。
   完了後、dev が復旧する。
6. 旧 apex ゾーンに他のレコードがあれば prd apex へ移送し、
   **お名前.com の NS を prd apex の4本へ切り替える**。
7. TTL 経過を**最低48時間**確認してから、旧 apex ゾーン
   `Z08969091QY06OFQT6YRF` を手動削除する。

### 既知の危険

- dev HostedZone の名前変更は**置換**になる。`WhiskeyDns:ExportsOutputRefHostedZoneDB99F866...`
  を `WhiskeyApp-Dev` が import しているため、import を外さずに
  `bash scripts/deploy.sh dev --dns` を実行すると「使用中 export の値変更」で失敗する。
- `WhiskeyCertificate-Dev` の `Certificate` と `WhiskeyApp-Dev` の `ApiCertificate` は
  `DomainValidationOptions` の変更で**置換**される。委任が公開 DNS に出る前に進めると
  ACM 検証待ちのままハングする。
- 旧 apex ゾーンは `RETAIN` で残り、削除するまで課金される。レジストラ切り替え後、
  最低48時間の TTL 経過を確認してから手順7で削除する。

#### クロスリージョン export writer の詰まり（2026-07-26 に dev・prd の双方で発生）

`crossRegionReferences: true` のスタック間参照は SSM パラメータ `/cdk/exports/<消費側スタック名>/<export名>`
を介して実現される。**消費側スタックを削除しても、このパラメータと参照情報が残る**ことがあり、
以後の更新が次のエラーで失敗し続ける。

```
Received response status [FAILED] from custom resource.
Message returned: Error: Some exports have changed!
/cdk/exports/<消費側スタック名>/<export名>
```

厄介なのは、**SSM パラメータを手動削除してもタグを消しても解消しない**点。writer は
CloudFormation 側に保持された旧 export 集合と比較するため、更新の経路では抜けられない。
`continue-update-rollback` も同じ理由で失敗し、`--resources-to-skip <writerの論理ID>` を
渡さないとロールバックすら完了しない。

有効な回避策は「writer に旧 export 集合を比較させない」ことの一手に尽きる。

1. **消費側スタックを構成から外す**（dev で採用）
   `-c enableCustomDomain=false` を付けると `WhiskeyCertificate-<Env>` がアプリから消え、
   `WhiskeyDns` の writer ごと削除されるため置換が通る。
   ただし**その状態のままでは誰も SSM パラメータを書かない**ので、証明書スタックを戻す前に
   フラグなしで `--dns` を打ち直して writer を復活させること。順序を誤ると
   `Parameters: [ssm:/cdk/exports/...] cannot be found` で証明書スタックが起動しない。
2. **writer 側スタックごと削除して新規 CREATE にする**（prd で採用）
   新規作成には比較対象の旧 export 集合が存在しないため、確実に通る。
   残留 SSM パラメータも併せて削除しておくこと。

#### AWS リソースを直接削除する前の確認（2026-07-26 に事故）

ACM 証明書の `InUseBy` は **CloudFront / API Gateway 等のサービス関連付けしか反映しない**。
CloudFormation スタックの所有権は判定できないため、`InUseBy: []` を「未使用」の根拠にしてはならない。
実際、`InUseBy: []` の証明書が `WhiskeyCertificate-Prd` の管理下にあり、削除してスタックを壊した。

CLI でリソースを直接削除する前に、必ず次を確認する。

- そのリソース ARN を管理する CloudFormation スタックが存在しないこと
- スタック一覧を引くときは `--stack-status-filter` を `CREATE_COMPLETE` / `UPDATE_COMPLETE`
  だけに絞らないこと。`UPDATE_ROLLBACK_FAILED` や `ROLLBACK_COMPLETE` のスタックが視界から漏れる
- 同名ドメインの証明書が複数枚ある場合は、CloudFront の
  `DistributionConfig.ViewerCertificate.ACMCertificateArn` を直接読んで現用を特定すること

## 📊 出力値の確認

```bash
# スタック出力の確認
aws cloudformation describe-stacks \
  --stack-name WhiskeyApp-Dev \
  --query 'Stacks[0].Outputs[*].[OutputKey,OutputValue]' \
  --output table
```

## 🔗 GitHub Actions設定

ワークフローは2本ある。

- `.github/workflows/deploy.yml`: PR と push で CI を回し、`main` への push で dev のフロントだけを配る。
  ロールは `WhiskeyGithubOidc`（dev アカウントのみ、`whiskey-github-actions-role-dev`）で、GitHub 環境 `dev` に結び付く。
- `.github/workflows/cdk-deploy.yml`: 手動起動（`workflow_dispatch`）で、`env`（dev / prd）と
  `target`（base / observability / frontend / all）を選ぶ。plan ジョブ（環境 `plan-<env>`。dev は承認なし、prd はオーナーの承認が必要）が
  lookup ロール経由の読み取り専用の `cdk diff` を取り、値を含まない要約を Job Summary に出す。
  deploy ジョブ（環境 `deploy-<env>`、オーナーの承認が必要）が `deploy.sh` を実行する。
  ロールは `WhiskeyGithubDeploy-<Env>`（`whiskey-gha-plan-<env>` / `whiskey-gha-deploy-<env>`）。

どちらのロールも、OIDC トークンの `aud` と `sub`（`repo:kter/whiskey:environment:<GitHub 環境名>`）の完全一致で信頼する。
`sub` にブランチは入らないので、GitHub 環境の「保護ブランチのみ」の設定が、別ブランチからの起動を止める唯一の境界になる。

### 初回セットアップ（オーナーが一度だけ）

1. 各アカウントに GitHub の OIDC プロバイダがあることを確かめる。スタックは作成も import もせず、ARN で参照するだけなので、
   無ければデプロイ後の AssumeRole が失敗する。
   ```bash
   PAGER=cat aws iam list-open-id-connect-providers --profile dev
   PAGER=cat aws iam list-open-id-connect-providers --profile prd
   # arn:aws:iam::<account>:oidc-provider/token.actions.githubusercontent.com が出ること
   ```
   prd に無い場合は、ここで止めて作り方を決める（CDK に import はしない）。
2. ロールのスタックを手元から適用する。
   ```bash
   cd infra
   AWS_PROFILE=dev bash scripts/deploy.sh dev --ci-roles --diff-only
   AWS_PROFILE=dev bash scripts/deploy.sh dev --ci-roles
   AWS_PROFILE=prd bash scripts/deploy.sh prd --ci-roles --diff-only --no-confirm
   AWS_PROFILE=prd bash scripts/deploy.sh prd --ci-roles --no-confirm
   ```
3. 出力の `PlanRoleArn` と `DeployRoleArn` を控える。
   ```bash
   PAGER=cat aws cloudformation describe-stacks --stack-name WhiskeyGithubDeploy-Dev --profile dev \
     --query 'Stacks[0].Outputs[*].[OutputKey,OutputValue]' --output table
   PAGER=cat aws cloudformation describe-stacks --stack-name WhiskeyGithubDeploy-Prd --profile prd \
     --query 'Stacks[0].Outputs[*].[OutputKey,OutputValue]' --output table
   ```
4. GitHub の Settings → Environments で4つの環境を作り、それぞれに環境変数 `AWS_ROLE_ARN` を置く。
   どの環境も Deployment branches は「Protected branches only」にする（必須）。

   | 環境 | 必須レビュアー | `AWS_ROLE_ARN` |
   |------|---------------|----------------|
   | `plan-dev` | なし | `WhiskeyGithubDeploy-Dev` の `PlanRoleArn` |
   | `plan-prd` | `kter` | `WhiskeyGithubDeploy-Prd` の `PlanRoleArn` |
   | `deploy-dev` | `kter` | `WhiskeyGithubDeploy-Dev` の `DeployRoleArn` |
   | `deploy-prd` | `kter` | `WhiskeyGithubDeploy-Prd` の `DeployRoleArn` |

   既存の環境 `dev`（`deploy.yml` 用）と `prd` はそのまま残す。
5. Actions タブから `CDK Deploy` を `env=dev`、`target=base` で起動し、plan の Summary と承認待ちを確かめる。

## 🌐 フロントエンド環境変数

デプロイ後、以下の環境変数をNuxt.jsアプリで使用できます：

```bash
NUXT_PUBLIC_USER_POOL_ID=<UserPoolId>
NUXT_PUBLIC_USER_POOL_CLIENT_ID=<UserPoolClientId>
NUXT_PUBLIC_REGION=ap-northeast-1
NUXT_PUBLIC_IMAGES_BUCKET=<ImagesBucketName>
NUXT_PUBLIC_API_BASE_URL=<API_URL>
NUXT_PUBLIC_ENVIRONMENT=dev|prod
```

## 🏗️ アーキテクチャ

VPC はなし（Lambda は VPC 外で実行）。全てサーバーレス・従量課金。

```
                         Internet
                            │
                    ┌───────▼───────┐        ┌──────────────┐
                    │  CloudFront   │        │  API Gateway │
                    │ (静的SPA配信) │         │  (REST + JWT) │
                    └───────┬───────┘        └───────┬──────┘
              ┌─────────────┴────────┐               │
        ┌─────▼─────┐        ┌───────▼──────┐   ┌────▼──────────────┐
        │ S3 WebApp │        │  S3 Images   │   │  Lambda 関数群      │
        │ (静的SPA) │        │(tmp/2日, logs)│◄──┤ search/list        │
        └───────────┘        └──────────────┘   │ drink-logs/analyze │
                                                 │ places/reconciler  │
                                                 └────┬──────┬────┬───┘
                          ┌───────────┬───────────────┘      │    │
                    ┌─────▼───┐ ┌─────▼────┐         ┌────────▼─┐ ┌▼──────────┐
                    │DynamoDB │ │ Cognito  │         │ Bedrock  │ │  Google   │
                    │(3 tables)│ │(認証/OAuth)│        │(Nova Lite)│ │  Places   │
                    └─────────┘ └──────────┘         └──────────┘ └───────────┘
```

## 🔧 設定カスタマイズ

### 本番ドメイン設定

`config/environments.ts` を編集：

```typescript
prod: {
  domain: 'your-actual-domain.com',
  allowedOrigins: ['https://your-actual-domain.com'],
  // SSL証明書ARN（Route53 + ACM使用時）
  // certificateArn: 'arn:aws:acm:...',
}
```

### 環境固有リソース設定

```typescript
// lib/whiskey-infra-stack.ts
natGateways: environment === 'prod' ? 2 : 1,  // 本番は冗長化
removalPolicy: environment === 'prod' 
  ? cdk.RemovalPolicy.RETAIN    // 本番はデータ保持
  : cdk.RemovalPolicy.DESTROY   // 開発は削除
```

## 📝 運用コマンド

### 差分確認

```bash
npx cdk diff -c env=dev
```

### リソース一覧

```bash
npx cdk list -c env=dev
```

### CloudFormationテンプレート生成

```bash
npx cdk synth -c env=dev
```

### スタック削除

```bash
npx cdk destroy -c env=dev
```

## 🔍 トラブルシューティング

### よくある問題

1. **Bootstrap未実行**
   ```bash
   npx cdk bootstrap
   ```

2. **権限不足**
   - AdministratorAccess または適切なIAM権限が必要

3. **バケット名重複**
   - S3バケット名にアカウントIDを含めているため通常は回避可能

4. **GitHub Actions権限エラー**
   - アカウントに `token.actions.githubusercontent.com` の OIDC プロバイダがあるか確認
   - GitHub 環境名がロールの `sub` 条件（`repo:kter/whiskey:environment:<環境名>`）と一致しているか、
     環境変数 `AWS_ROLE_ARN` がその環境のロールを指しているか確認

### デバッグ

```bash
# CDKログ有効化
export CDK_DEBUG=true
npx cdk deploy -c env=dev --verbose
```

## 📚 参考リンク

- [AWS CDK Developer Guide](https://docs.aws.amazon.com/cdk/)
- [AWS CDK API Reference](https://docs.aws.amazon.com/cdk/api/v2/)
- [GitHub Actions OIDC](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect)

## 🤝 コントリビューション

1. 環境設定ファイルのカスタマイズ
2. セキュリティ設定の見直し
3. コスト最適化の提案
4. モニタリング・アラートの追加
