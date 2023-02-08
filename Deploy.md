## AWS のsetup

[AWS の開発環境を設定する方法 \| はじめに](https://aws.amazon.com/jp/getting-started/guides/setup-environment/)  

## ECSへのデプロイ

基本的には、`docker compose up`をやると、勝手にデプロイしてくれる！

- 全体の流れ  
  [docker\-compose\.ymlを全自動でAWS ECSにデプロイ](https://zenn.dev/thr3a/articles/b71b16c88387d2)  
  [Docker composeとAWS\(ECR/ECS\)デプロイ](https://zenn.dev/soreiyu/articles/29fe1cacc071bd)  
  [docker\-compose\.ymlを使ったAWS ECS\+Fargate構築・デプロイ \- Qiita](https://qiita.com/morita-toyscreation/items/e30cd35133f0b3f81452)  
 - 公式サイト  
  [Deploy applications on Amazon ECS using Docker Compose \| Containers](https://aws.amazon.com/jp/blogs/containers/deploy-applications-on-amazon-ecs-using-docker-compose/)  
  [ECS での Docker コンテナーのデプロイ \| Docker ドキュメント](https://matsuand.github.io/docs.docker.jp.onthefly/cloud/ecs-integration/)  
  [Using Amazon ECR with the AWS CLI \- Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html)

## その他　やったこと

- 環境変数 整理 (deploy/front-build ブランチ)
   - 適切な値を使うようにした。(udemy など)
   - localhost をハードコーティングしてる箇所を環境変数を使うようにした。
- frontend もbuild して、nginx を使うようにした。(deploy/front-build ブランチ)  
  [Vue\.js アプリケーションを Docker 化する — Vue\.js](https://jp.vuejs.org/v2/cookbook/dockerize-vuejs-app.html)  
  [静的サイトのデプロイ \| Vite](https://ja.vitejs.dev/guide/static-deploy.html)  
  [Node\.js Web アプリケーションを Docker 化する \| Node\.js](https://nodejs.org/ja/docs/guides/nodejs-docker-webapp/)  
- 本番環境で、:3000 がurl に現れないようにした。(deploy/proxy-back ブランチ)
  - localhost/api にアクセスした際、nginx がhttp://backend:3000 に飛ばす。  
    [Vite\+FastAPI\+NGINX\+Dockerの環境構築 \- Qiita](https://qiita.com/gaitou2048/items/4c187ff3ed60de1cb366)  
    [nginxのproxy\_passでハマった \- Qiita](https://qiita.com/master-of-sugar/items/6dc7c03a1f600c1ec24a)  
  - websocket の場合、uri が/socket.io/ になるっぽい。  
    [Behind a reverse proxy \| Socket\.IO](https://socket.io/docs/v3/reverse-proxy/)