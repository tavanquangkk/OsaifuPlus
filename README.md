```
# 1️⃣ 認証・ユーザー関連
エンドポイント	メソッド	説明	リクエスト例	レスポンス例	認証
/api/auth/signup	POST	新規ユーザー登録	{ "email": "...", "password": "...", "name": "..." }	{ "id": 1, "email": "...", "name": "..." }	なし
/api/auth/login	POST	ログイン、JWT発行	{ "email": "...", "password": "..." }	{ "token": "jwt_token" }	なし
/api/users/me	GET	自分のプロフィール取得	なし	{ "id": 1, "email": "...", "name": "..." }	Bearer JWT
/api/users/me	PUT	プロフィール更新	{ "name": "...", "email": "..." }	{ "id": 1, "email": "...", "name": "..." }	Bearer JWT
# 2️⃣ カテゴリ管理
エンドポイント	メソッド	説明	リクエスト例	レスポンス例	認証
/api/categories	GET	カテゴリ一覧取得	なし	[ { "id": 1, "name": "食費" }, ... ]	Bearer JWT
/api/categories	POST	カテゴリ追加	{ "name": "交通費" }	{ "id": 2, "name": "交通費" }	Bearer JWT
/api/categories/{id}	PUT	カテゴリ編集	{ "name": "外食" }	{ "id": 1, "name": "外食" }	Bearer JWT
/api/categories/{id}	DELETE	カテゴリ削除	なし	{ "success": true }	Bearer JWT
# 3️⃣ 取引管理
エンドポイント	メソッド	説明	リクエスト例	レスポンス例	認証
/api/transactions	GET	取引一覧取得（月・カテゴリフィルタ付き）	?month=2025-10&categoryId=1	[ { "id": 1, "date": "2025-10-29", "amount": 1000, "categoryId": 1, "memo": "ランチ" }, ... ]	Bearer JWT
/api/transactions	POST	取引追加	{ "date": "2025-10-29", "amount": 1200, "categoryId": 2, "memo": "電車代" }	{ "id": 2, ... }	Bearer JWT
/api/transactions/{id}	PUT	取引編集	{ "amount": 1300 }	{ "id": 2, "amount": 1300, ... }	Bearer JWT
/api/transactions/{id}	DELETE	取引削除	なし	{ "success": true }	Bearer JWT
# 4️⃣ 予算管理
エンドポイント	メソッド	説明	リクエスト例	レスポンス例	認証
/api/budgets	GET	月別予算一覧取得	?month=2025-10	[ { "categoryId": 1, "budget": 30000 }, ... ]	Bearer JWT
/api/budgets	POST	予算追加	{ "month": "2025-10", "categoryId": 1, "budget": 35000 }	{ "id": 1, ... }	Bearer JWT
/api/budgets/{id}	PUT	予算編集	{ "budget": 40000 }	{ "id": 1, "budget": 40000 }	Bearer JWT
/api/budgets/{id}	DELETE	予算削除	なし	{ "success": true }	Bearer JWT
# 5️⃣ レポート・分析（簡易版）
エンドポイント	メソッド	説明	リクエスト例	レスポンス例	認証
/api/reports/monthly	GET	月次収支グラフデータ	?month=2025-10	{ "totalIncome": 50000, "totalExpense": 35000, "categoryBreakdown": { "食費": 15000, "交通費": 5000 } }	Bearer JWT
/api/reports/category	GET	カテゴリ別支出比率	?month=2025-10	[ { "category": "食費", "amount": 15000, "ratio": 0.43 }, ... ]	Bearer JWT


# osaifu-plus

This project uses Quarkus, the Supersonic Subatomic Java Framework.

If you want to learn more about Quarkus, please visit its website: <https://quarkus.io/>.

## Running the application in dev mode

You can run your application in dev mode that enables live coding using:

```shell script
./mvnw quarkus:dev
```
```

> **_NOTE:_**  Quarkus now ships with a Dev UI, which is available in dev mode only at <http://localhost:8080/q/dev/>.

## Packaging and running the application

The application can be packaged using:

```shell script
./mvnw package
```

It produces the `quarkus-run.jar` file in the `target/quarkus-app/` directory.
Be aware that it’s not an _über-jar_ as the dependencies are copied into the `target/quarkus-app/lib/` directory.

The application is now runnable using `java -jar target/quarkus-app/quarkus-run.jar`.

If you want to build an _über-jar_, execute the following command:

```shell script
./mvnw package -Dquarkus.package.jar.type=uber-jar
```

The application, packaged as an _über-jar_, is now runnable using `java -jar target/*-runner.jar`.

## Creating a native executable

You can create a native executable using:

```shell script
./mvnw package -Dnative
```

Or, if you don't have GraalVM installed, you can run the native executable build in a container using:

```shell script
./mvnw package -Dnative -Dquarkus.native.container-build=true
```

You can then execute your native executable with: `./target/osaifu-plus-1.0.0-SNAPSHOT-runner`

If you want to learn more about building native executables, please consult <https://quarkus.io/guides/maven-tooling>.

## Related Guides

- REST Jackson ([guide](https://quarkus.io/guides/rest#json-serialisation)): Jackson serialization support for Quarkus REST. This extension is not compatible with the quarkus-resteasy extension, or any of the extensions that depend on it
- Kotlin ([guide](https://quarkus.io/guides/kotlin)): Write your services in Kotlin

## Provided Code

### REST

Easily start your REST Web Services

[Related guide section...](https://quarkus.io/guides/getting-started-reactive#reactive-jax-rs-resources)
