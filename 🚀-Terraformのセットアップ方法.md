## 🙏 はじめに
個人で試す分にはローカルのtfstateを使ってて問題ないことが多いはずなので、カジュアルにTerraformを実行できるよう、backendの設定などは入れていません。もしチームで同じリソースを使って練習したい場合はご自身でGCSなどのbackend先を追加してご利用ください。

---

Terraformを使って、書籍で扱うGCPリソースを構築する手順をまとめています。  
MacOSを例に作成していますので、他OSを使用される方は適宜読み替えてください。

## 1. tfenvをインストール
ローカルにTerraform `0.14.6` がすでに入っている方は読み飛ばして構いません。
以下の方々は対象です。
- ローカルにTerraformがインストールされていない
- Terraformは入っているが、別バーションを利用している

今回は、Terraformのバージョンをローカルで切り替えられるように、 `tfenv` を導入します。

```
brew update
brew install tfenv
...

# 正常にインストールできたら、以下を実行し、 Terraform `0.14.6` が使えることを確認してください。
tfenv install 0.14.6
tfenv use 0.14.6
terraform --version
# => Terraform v0.14.6
```

tfenvをインストールできない場合は、あらかじめ既にTerraformがインストールされている場合もあります。その場合は、Terraformを削除してから再実施してください。


## 2. このリポジトリをclone

```
git clone https://github.com/tacumai/isucon-no-susume-provisioning.git
cd isucon-no-susume-provisioning
```



### 3. Terraform用サービスアカウントを作成
実際にGCPリソースを構築する場合、構築可能な権限をTerraformに持たせて実行する必要があります。  
この権限（サービスアカウント）を作成し、Terraformがこの権限を持てるように、credentialsを読み込ませます。

#### 🗝 3-1. サービスアカウントをマネージドコンソールで作成
🗝 必要な権限（後日IAM名に変えます。とりいそぎ。）
- `roles/compute.instanceAdmin`
- `roles/compute.networkAdmin`

サービスアカウントを作成したら、JSONキーを発行し、中身をクリップボードに貼り付けてください。  
以下、作業を行なってください。
```
# リポジトリルートで
vim credentials.json
=> クリップボードに貼り付けたJSONキーをこのファイルに書き込み、保存。

ls -la
drwxr-xr-x   8 tacuma  staff   256  2 15 17:03 .
drwxr-xr-x+ 91 tacuma  staff  2912  2 15 16:37 ..
drwxr-xr-x  12 tacuma  staff   384  2 15 17:11 .git
-rw-r--r--   1 tacuma  staff   894  2 14 16:49 .gitignore
-rw-r--r--   1 tacuma  staff  1412  2 15 17:03 README.md
drwxr-xr-x   2 tacuma  staff    64  2 14 16:13 ansible
-rw-r--r--   1 tacuma  staff  2300  2 14 17:32 credentials.json
drwxr-xr-x   7 tacuma  staff   224  2 15 16:43 terraform
```
こうなってればOKです 🙆‍♀️
ルートに `credentials.json` という名前でサービスアカウントを配置すると、 .gitignoreで該当ファイルを無視するようにしているため、githubに上げても公開されません。

### 4. Terraformを実行
実行時に変数入力を求めらます。
- var.gcp_project_name: あなたのGCPプロジェクト名
- var.team_name: あなたのチーム名。なんでもよいです。リソースのprefixに使われます

```
cd terraform
terraform init
terraform plan

# 結果が問題なければ
terraform apply
```