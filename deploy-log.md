# FL-demo デプロイログ

## OSセットアップ
### 初期設定
```shell
#Ubuntu 20.04
sudo apt update && apt upgrade -y
sudo apt -y install language-pack-ja
sudo update-locale LANG=ja_JP.UTF8
sudo timedatectl set-timezone Asia/Tokyo
```

### install docker
https://docs.docker.com/engine/install/ubuntu/

```shell
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update && sudo apt-get install docker-ce docker-ce-cli containerd.io
```

### install docker compose
https://docs.docker.com/compose/cli-command/#install-on-linux
composeはユーザ単位でインストールするらしい．
今回はrootにインストール．
```shell
#docker compose install
sudo -i
 DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
mkdir -p $DOCKER_CONFIG/cli-plugins
 curl -SL https://github.com/docker/compose/releases/download/v2.2.3/docker-compose-linux-x86_64 -o $DOCKER_CONFIG/cli-plugins/docker-compose
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose

sudo reboot
```

### netplan
DHCP下でもIPをできるだけ保持するように設定．
```shel
sudo cp 00-installer-config.yaml 01-critical.yaml
sudo vi 01-critical.yaml
```
```shell
cat 01-critical.yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      dhcp4: true
      critical: true
  version: 2
```

```shell
sudo netplan apply
```

## deploy

```
sudo -i
git clone https://github.com/kusumotolab/FL-online-demo.git
cd FL-online-demo/
docker compose -f ./compose.yml up --build
```
~~https://github.com/kusumotolab/FL-online-demo/blob/main/frontend/.env.production
にホスト名 or IPを追記する．~~ （[`62f09ca`](https://github.com/kusumotolab/FL-online-demo/commit/62f09cadf3cd20bae8ec855df74b5e547b73eae7)で不要になった）