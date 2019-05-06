
## server setup

cloud: GCP  
os image: Ubuntu 17.04

### rbenv & ruby

rbenvは system wide install

```
sudo apt-get install git build-essential libssl-dev libreadline-dev
# sudo yum install git gcc gcc-c++ openssl-devel readline-devel bzip2
sudo git clone git://github.com/sstephenson/rbenv.git /usr/local/rbenv
sudo git clone git://github.com/sstephenson/ruby-build.git /usr/local/rbenv/plugins/ruby-build
```

rootで作業するので　sudoは省略
```
cat << 'EOS' > /etc/profile.d/rbenv.sh
export RBENV_ROOT="/usr/local/rbenv"
export PATH="${RBENV_ROOT}/bin:${PATH}"
eval "$(rbenv init --no-rehash -)"
EOS
sudo sh /etc/profile.d/rbenv.sh # 最初の1回だけ
```


setup ruby
```
# source /etc/profile.d/rbenv.sh
# rbenv install 2.4.2
# rbenv global 2.4.2
# rbenv rehash
# gem install bundler --no-ri --no-rdoc
```

### mysql

```
apt-get install mysql-server libmysqlclient-dev
# yum install mariadb-server mariadb-devel
```

utf8mb4の設定をしたかったが、一筋縄でいかなそうだった。  
今必要としていないのでdefaultから変更せず。

### nginx

```
apt-get install nginx
```

/etc/nginx/conf.d/rails-angular-example.conf
```
upstream rails-angular-example {
    server unix:/var/www/rails-angular-example/shared/tmp/sockets/puma.sock fail_timeout=0;
}

server {
    listen 80;
    server_name IPアドレス
    root /var/www/rails-angular-example/current/public;

    location ~ ^/assets/ {
      root /var/www/rails-angular-example/current/public;
    }

    try_files $uri/index.html $uri @rails-angular-example;

    location / {
        proxy_pass http://rails-angular-example;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    }

    error_page 500 502 503 504 /500.html;
    client_max_body_size 4G;
    keepalive_timeout 10;
}
```

## create deploy user

```
chown -R www-data:www-data /var/www/
chmod -R 770 /var/www/
useradd -s /bin/bash deploy
gpasswd -a deploy www-data
```

`deploy` userでloginできるようにしておく
```
su deploy
ssh-keygen
```