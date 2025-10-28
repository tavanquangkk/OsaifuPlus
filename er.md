# 家計管理アプリ ER 図

## 1️⃣ テーブル候補

### users（ユーザー）

| カラム名   | 型        | 備考   |
| ---------- | --------- | ------ |
| id         | UUID      | PK     |
| name       | String    |        |
| email      | String    | unique |
| password   | String    | hashed |
| created_at | timestamp |        |
| updated_at | timestamp |        |

### categories（カテゴリ）

| カラム名   | 型        | 備考             |
| ---------- | --------- | ---------------- |
| id         | UUID      | PK               |
| user_id    | UUID      | FK → users.id    |
| name       | String    | 例：食費、交通費 |
| type       | ENUM      | INCOME / EXPENSE |
| created_at | timestamp |                  |
| updated_at | timestamp |                  |

### transactions（取引）

| カラム名    | 型        | 備考               |
| ----------- | --------- | ------------------ |
| id          | UUID      | PK                 |
| user_id     | UUID      | FK → users.id      |
| category_id | UUID      | FK → categories.id |
| amount      | Decimal   |                    |
| date        | Date      |                    |
| memo        | String    | optional           |
| type        | ENUM      | INCOME / EXPENSE   |
| created_at  | timestamp |                    |
| updated_at  | timestamp |                    |

### budgets（月予算）

| カラム名    | 型        | 備考                  |
| ----------- | --------- | --------------------- |
| id          | UUID      | PK                    |
| user_id     | UUID      | FK → users.id         |
| category_id | UUID      | FK → categories.id    |
| month       | Date      | YYYY-MM-01 で月を管理 |
| amount      | Decimal   |                       |
| created_at  | timestamp |                       |
| updated_at  | timestamp |                       |

---

## 2️⃣ リレーションシップ

-   users → categories = 1 : N （1 ユーザーが複数のカテゴリを持つ）
-   users → transactions = 1 : N （1 ユーザーが複数の取引を持つ）
-   categories → transactions = 1 : N （カテゴリに紐づく取引が複数）
-   users → budgets = 1 : N （1 ユーザーが月ごとの予算を複数持つ）
-   categories → budgets = 1 : N （カテゴリに紐づく月予算が複数）

---

### FK 線

-   `users.id → categories.user_id`
-   `users.id → transactions.user_id`
-   `categories.id → transactions.category_id`
-   `users.id → budgets.user_id`
-   `categories.id → budgets.category_id`
