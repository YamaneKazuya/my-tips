
# laravelフレームワークのチップス

## 概要
docker環境でlaravelフレームワークの基本構築方法を作る
また、活用方法をまとめておく場所

## first Setup

### 1. Clone
git clone

### 2. laravelプロジェクトを作成
composer create-project laravel/laravel . "12.*"

### 3. AppKeyを作成
php artisan key:generate

### 4. mysql キャッシュテーブルを作成する
php artisan cache:table
php artisan migrate

---
## メモ
### [laravel boost](https://laravel.com/docs/12.x/boost)

バッググラウンドで起動する<br>
php artisan boost:mcp > /dev/null 2>&1 &
