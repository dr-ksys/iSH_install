# iSH_install
Настроить зеркало:
echo https://mirror.yandex.ru/mirrors/alpine/v3.23/main > /etc/apk/repositories
echo https://mirror.yandex.ru/mirrors/alpine/v3.23/community >> /etc/apk/repositories
apk upgrade && apk fix

