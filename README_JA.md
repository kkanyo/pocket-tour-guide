# GF2Tool

言語：**[한국어](README.md) | [English](README_EN.md)**

> ゲーム **「ドールズフロントライン2：エクシリウム」**のキャラクター情報を登録・閲覧できるWebサービスです。

キャラクターの基本情報とステータスをデータベースに保存し、Web画面から一覧や詳細を確認できます。

このプロジェクトは商用サービスではありません。C++・Goによるサーバー開発経験をもとに、**JavaとSpring BootのWeb開発構成を学ぶために作成した個人学習プロジェクト**です。

## プロジェクト概要

| 項目 | 内容 |
| --- | --- |
| 形式 | 個人学習プロジェクト |
| 状況 | 開発中 |
| 主な機能 | キャラクター登録、一覧表示、ステータス表示、ページング、多言語UI |
| 学習テーマ | REST API、レイヤー分割、JPAの関連付け、入力値検証、例外処理、テスト |
| リポジトリ | [github.com/kkanyo/GF2Tool](https://github.com/kkanyo/GF2Tool) |

## 作成した理由

ゲームキャラクターには、名前、役割、武器種、ステータスなど、互いに関係する多くの情報があります。これらを一か所で管理したいと考えました。

機能を作りながら、次の基本的な流れを学ぶことを目標にしました。

1. Web画面がサーバーへ情報をリクエストします。
2. サーバーがリクエスト内容を確認します。
3. 必要な処理を行い、データベースに情報を保存するか、保存された情報を取得します。
4. 処理結果またはエラーを統一した形式で返します。

## 主な機能

| 機能 | 説明 | 状況 |
| --- | --- | --- |
| キャラクター一覧 | キャラクター情報をページ単位で取得します。 | 実装済み |
| ステータス表示 | キャラクターIDから攻撃力、防御力、体力などを取得します。 | 実装済み |
| キャラクター登録 | 基本情報とステータスをまとめて保存します。 | 実装済み |
| 入力値検証 | 名前の未入力や不正なステータス値を確認します。 | 実装済み |
| 共通エラーレスポンス | データがない場合やリクエストが不正な場合に、同じ形式でエラーを返します。 | 実装済み |
| 一覧フィルター | 名前、属性、レアリティ、武器種、役割で画面の一覧を絞り込みます。 | 実装済み |
| 多言語UI | 韓国語、英語、日本語に対応します。 | 実装済み |
| 更新・削除 | 保存したキャラクター情報を変更または削除します。 | 実装予定 |
| ログイン・権限 | 管理者だけがデータを管理できるようにします。 | 実装予定 |

## 処理の流れ

```mermaid
flowchart LR
    A[ユーザー] --> B[React画面]
    B --> C[Spring Boot API]
    C --> D[Service]
    D --> E[(MySQL)]
```

バックエンドは役割ごとにコードを分けています。

- **Controller**: Webリクエストを受け取り、レスポンスを返します。
- **Service**: 登録や取得など、必要な処理を行います。
- **Repository**: データベースに情報を保存したり、検索したりします。
- **DTO**: 画面とサーバーの間で受け渡すデータの形を定義します。
- **Entity**: データベースに保存するデータ構造を表します。

## 実装時に考えたこと

### 1. キャラクター情報とステータスを分けて保存

名前・役割などの基本情報は`Doll`、攻撃力・体力などのステータスは`DollStat`に分けました。

- 2つのEntityを1対1の関係で接続しました。
- `CascadeType.ALL`を使用し、キャラクターとステータスをまとめて保存します。
- 一覧表示で不要なステータスまで取得しないよう、遅延読み込みを設定しました。
- 登録処理は1つのトランザクション内で行います。

### 2. 不正な入力とエラーを統一して処理

登録リクエスト用DTOに`@NotBlank`、`@NotNull`、`@Min`の検証ルールを設定しました。

例外は`@RestControllerAdvice`でまとめて処理します。エラーが発生すると、ステータス、メッセージ、エラーコード、発生時刻、リクエストパスを同じ形式で返します。

```json
{
  "status": "NOT_FOUND",
  "message": "Doll not found",
  "errorCode": "DOLL_NOT_FOUND",
  "timestamp": "2026-07-18T00:00:00Z",
  "path": "/api/v1/dolls/999/stat"
}
```

### 3. 検索条件が変わっても再利用できるクエリ

QueryDSLの`BooleanExpression`を使用し、名前、属性、レアリティ、武器種、役割の条件を必要に応じて組み合わせられるRepository検索を作成しました。

現在、この検索処理はRepositoryとテストには実装されていますが、Controller APIにはまだ接続していません。Web画面のフィルターも、取得したデータをブラウザ側で絞り込む方式です。次の段階では、検索条件とページングをサーバー側でまとめて処理できるようにします。

### 4. API仕様からフロントエンドコードを生成

Springdoc OpenAPIでバックエンドのAPI仕様を作成し、OpenAPI GeneratorでTypeScript Axiosコードを生成するように設定しました。フロントエンドは、生成された型とAPIクラスを使ってサーバーと通信します。

これにより、サーバーのリクエスト・レスポンス形式が変わった場合、フロントエンドの型の不一致を見つけやすくしました。

## テスト

JUnit 5、Mockito、MockMvc、H2を使用し、バックエンドの各レイヤーを分けて確認します。

| 対象 | 確認する内容 |
| --- | --- |
| Controller | HTTPステータス、レスポンスデータ、`Location`ヘッダー、入力値検証 |
| Service | 一覧の変換、詳細取得、保存処理の呼び出し、データがない場合の例外 |
| Repository | 1対1関連データの保存、ページング、QueryDSLの単一・複合条件検索 |
| 例外処理 | ビジネスエラー404、予期しないエラー500、入力値検証エラー400 |

現在、リポジトリには上記の内容を確認する**23個のバックエンドテストメソッド**があります。

```bash
cd backend

# Windows
gradlew.bat test

# macOS / Linux
./gradlew test
```

## 技術スタック

### Backend

| 技術 | 用途 |
| --- | --- |
| Java 21, Spring Boot 3.5 | REST APIとサーバーロジックの作成 |
| Spring Data JPA | Entityの保存と基本検索 |
| QueryDSL | 複数の検索条件を組み合わせるクエリの作成 |
| Bean Validation | リクエストデータの検証 |
| MySQL 8.0 | サービスデータの保存 |
| Springdoc OpenAPI | API仕様とSwagger UIの提供 |
| Gradle | ビルドとライブラリ管理 |

### Frontend

| 技術 | 用途 |
| --- | --- |
| React 19, TypeScript | Web画面とデータ型の作成 |
| Vite | 開発サーバーとフロントエンドのビルド |
| Tailwind CSS | レスポンシブな画面の作成 |
| Axios | バックエンドAPIの呼び出し |
| i18next | 韓国語・英語・日本語への対応 |
| OpenAPI Generator | API仕様からTypeScriptクライアントを生成 |

### Test & Environment

| 技術 | 用途 |
| --- | --- |
| JUnit 5, AssertJ | テストの作成と結果確認 |
| Mockito, MockMvc | ServiceとAPIを分離したテスト |
| H2 | Repositoryテスト用データベース |
| Docker Compose | ローカルMySQL環境の実行 |

## 主なAPI

| Method | URL | 説明 |
| --- | --- | --- |
| `GET` | `/api/v1/dolls?page=0&size=10` | キャラクター一覧を取得 |
| `GET` | `/api/v1/dolls/{id}/stat` | キャラクターのステータスを取得 |
| `POST` | `/api/v1/dolls` | キャラクターとステータスを登録 |

サーバーの起動後、`http://localhost:8080/swagger-ui/index.html`でAPIの確認と実行ができます。

## 実行方法

### 1. 必要なソフトウェア

- Java 21
- Node.js 20.19以上、または22.12以上
- Docker
- Git

### 2. プロジェクトを取得

```bash
git clone https://github.com/kkanyo/GF2Tool.git
cd GF2Tool
```

### 3. 環境変数を設定

プロジェクトルートの`.env.example`をコピーして`.env`ファイルを作成し、ローカル環境の値を入力します。

```env
DATASOURCE_URL_LOCAL=jdbc:mysql://localhost:3307/gf2tool_db
MYSQL_ROOT_PASSWORD=使用するルートパスワード
MYSQL_USER=使用するユーザー名
MYSQL_PASSWORD=使用するパスワード
```

`.env`にはパスワードが含まれるため、GitHubには登録しません。

### 4. MySQLを起動

```bash
docker compose up -d
docker compose ps
```

ローカルPCの`3307`番ポートを、MySQLコンテナの`3306`番ポートへ接続します。

### 5. バックエンドを起動

```bash
cd backend

# Windows
gradlew.bat bootRun

# macOS / Linux
./gradlew bootRun
```

- API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`

### 6. フロントエンドを起動

新しいターミナルを開いて実行します。

```bash
cd frontend
npm install
npm run dev
```

- Web: `http://localhost:5173`

## プロジェクト構成

```text
GF2Tool
├── backend
│   ├── src/main/java/com/kkanyo/gf2tool
│   │   ├── domain       # キャラクター・武器関連のコード
│   │   └── global       # 共通設定と例外処理
│   └── src/test         # バックエンドテスト
├── frontend
│   └── src
│       ├── api          # OpenAPIから生成したAPIコード
│       ├── components   # 共通UIコンポーネント
│       ├── pages        # 一覧・登録画面
│       └── types        # 画面で使用する型と表示名
├── sql                  # データベース関連SQL
└── docker-compose.yml   # MySQLの実行設定
```

## 現在の範囲と今後の改善

現在は、基本的な登録・取得の流れを学習し、確認している段階です。次の機能はまだ実装していません。

- サーバー検索APIとQueryDSL検索処理の接続
- キャラクター情報の更新・削除
- 重複データの検証
- 管理者ログインと権限管理
- フロントエンドの自動テスト
- アプリケーションのDockerイメージと本番環境へのデプロイ
- CI/CD、ログ収集、モニタリング

## AIの利用範囲

開発では、AIコーディングエージェントを使って機能の初期実装や定型コードを作成しました。特にフロントエンドとテストコードでは、AIの支援を多く受けています。

私はプロジェクトの機能を決め、実行結果を確認し、バックエンドを中心に生成されたコードの流れや概念を分析する形で進めました。現在は、次の内容を自分の言葉で説明できるように学習しています。

- Controller、Service、Repositoryを分ける理由
- SpringのIoC・DIとコンストラクタインジェクション
- EntityとDTOを分ける理由
- JPAの関連付けとトランザクション
- 入力値検証と共通例外処理の流れ
- 各レイヤーのテスト目的と違い

今後追加する主要なバックエンド機能とテストについては、自分で設計・実装する割合を増やすことを目標にしています。