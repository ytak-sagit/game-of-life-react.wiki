# 必要なパッケージ群のインストール

HTTPS経由でインストールできるように、必要パッケージ群をインストール
```bash
sudo apt install ca-certificates curl gnupg lsb-release
```

# Docker

## Docker の公式 GPG キーの取得

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

## リポジトリ更新

```bash
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
```

## Docker Engineのインストール

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo apt update
```

## sudoなしで Docker を実行できるように権限設定

```bash
sudo usermod -aG docker $USER

## 一旦 `exit` で終了
exit
```

再度ターミナルを起動して Ubuntu へログインする

```bash
## docker が追加されたことを確認（表示された結果内に docker があればOK）
id -nG
```

## 動作確認

```bash
docker container run --rm hello-world
#> Hello from Docker!
#> This message shows that your installation appears to be working correctly.
#> ...

## ダウンロードしたイメージ一覧を確認
docker images

## イメージを強制削除
docker rmi -f hello-world
```

# Docker Compose

Dockerインストールの手順で、Docker Composeもインストール済

```bash
# version確認
docker compose version
#> Docker Compose version v2.29.1
```
