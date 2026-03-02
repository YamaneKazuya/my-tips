FROM php:8.4-fpm-alpine

#composer コマンドを使用できるように composer公式Dockerイメージからコピーしてくる
COPY --from=composer:2.9 /usr/bin/composer /usr/bin/composer

# autoconf PHP 拡張（特に PECL）のビルドに必要な設定生成ツール
# build-base C/C++ コンパイラや関連ツールを含むビルドツールセット
# yaml-dev yaml PHP 拡張のビルドに必要な開発用ヘッダーファイルとライブラリ
# linux-headers Linux カーネルのヘッダーファイルを提供するパッケージで、特定の PHP 拡張のビルドに必要な場合がある
# nodejs npm Node.js と npm をインストールするためのパッケージ
# linux-headers Linux カーネルのヘッダーファイルを提供するパッケージで、特定の PHP 拡張のビルドに必要な場合がある
# pecl install ... PECL を使用して PHP 拡張をインストールするコマンド
# docker-php-ext-install ... 公式 PHP Docker イメージに組み込まれたスクリプトで、PHP 拡張をインストールするための便利な方法を提供するコマンド
# docker-php-ext-enable ... 公式 PHP Docker イメージに組み込まれたスクリプトで、PHP 拡張を有効化するための便利な方法を提供するコマンド
RUN apk --update add curl \
    && set -ex \
    && apk --no-cache add bash autoconf build-base yaml-dev linux-headers nodejs npm\
    && pecl install redis yaml apcu msgpack \
    && docker-php-ext-install bcmath pdo_mysql \
    && docker-php-ext-enable redis

WORKDIR /var/www/html