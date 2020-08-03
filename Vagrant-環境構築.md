## epelインストール
yum -y install epel-release
## remiインストール
yum -y install http://rpms.famillecollet.com/enterprise/remi-release-7.rpm

## php周りインストール
yum -y install --enablerepo=epel,remi,remi-php73 php php-devel php-mbstring php-pdo php-xml php-gd php-fpm php-mysqlnd php-pecl-zip php-phar libzip5 php-mysql php73-php-intl php-opcache php-pecl-apcu
vi /etc/php.d/20-intl.ini

##以下を記述
extension=/opt/remi/php72/root/usr/lib64/php/modules/intl.so

## httpd再起動
systemctl httpd restart

## mysql5.7サーバー インストール
yum localinstall http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm 
yum install -y mysql-community-server

## mysqkl起動
systemctl start mysqld
systemctl enable mysqld

## パスワード設定
cat /var/log/mysqld.log | grep root
2019-01-24T17:10:57.681293Z 1 [Note] A temporary password is generated for root@localhost: [ここにパスワードの文字が記載されているはず]
mysql -u root -p //上記のパスワードでログイン

※8文字以上かつ英大文字・小文字・数字・記号を含めないとエラーで返されます。
SET PASSWORD=PASSWORD('Test@1234');

## 文字コード設定
vi /etc/my.cnf

//以下をファイルの末尾に追記
character_set_server=utf8
skip-character-set-client-handshake
validate-password=OFF

systemctl restart mysqld //再起動させて変更を反映させる

## ユーザー追加
CREATE USER 'ユーザ名'@'%' IDENTIFIED BY 'パスワード';
GRANT ALL PRIVILEGES ON *.* TO "ユーザ名"@"%";

## コンポーザーインストール
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
mv composer.phar /usr/local/bin/composer
alias composer="php /usr/local/bin/composer"

## ホストファイル設定

vi /etc/httpd/conf.d/

NameVirtualHost *:80
<VirtualHost *:80>
    ServerName ドメイン名
    DocumentRoot /var/www/html/

    <Directory /var/www/html/>
        Options All
        AllowOverride All
        Order allow,deny
        Allow from all
   </Directory>
</VirtualHost>
<Directory /var/www/html/>
	EnableMMAP Off
	EnableSendfile Off
</Directory>

##.htaccess有効

vi /etc/httpd/conf/httpd.conf

<Directory "/var/www">
    # AllowOverride None ←コメントアウト
    AllowOverride All    ←追加
    # Allow open access:
    Require all granted
</Directory>

##httpd再起動

systemctl restart httpd

##コンポーザーインストール
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"

## インストール確認
./composer.phar -v

##エイリアス設定
mv composer.phar /usr/local/bin/composer
alias composer="php /usr/local/bin/composer"

##エイリアス確認
composer -v

## キャッシュの生成先を変える
app/config/eccube/packages/framework.yaml

framework.yaml
12行目
#save_path: '%kernel.project_dir%/var/sessions/%kernel.environment%'　←コメントアウト
save_path: '/tmp' ←追加

サイトをチェックする