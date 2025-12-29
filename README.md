# 🌊 Flink + Kafka + Iceberg ストリーミング検証環境

Apache FlinkでKafkaからIcebergへのストリーミング書き込みを検証する環境です。

## 🏗️ アーキテクチャ

```mermaid
flowchart LR
    Producer[Producer] --> Kafka[Kafka<br>KRaft mode<br>:9092]
    Kafka --> Flink[Flink Cluster<br>JobManager :8081<br>TaskManager]
    Flink --> Catalog[REST Catalog<br>:8181]
    Catalog --> MinIO[MinIO<br>:9000 / :9001]
```

## 🚀 クイックスタート

### 1. 環境の起動

```bash
cd flink-kafka-iceberg-lab
docker compose up -d
```

初回起動時はDockerイメージのビルドに数分かかります。

### 2. サービスの確認

| サービス | URL | 用途 |
|---------|-----|------|
| Flink Web UI | http://localhost:8081 | ジョブ監視 |
| MinIO Console | http://localhost:9001 | ストレージ管理（admin/password） |

> ⚠️ **TaskManagerが起動していない場合があります**
> 
> Flink Web UIの「Task Managers」タブで確認し、表示されていなければ以下を実行してください。
> ```bash
> docker compose up -d taskmanager
> ```

### 3. Flink SQL Clientの起動

```bash
docker compose run --rm sql-client
```

起動時にIcebergカタログが自動登録されます。

### 4. Kafkaトピックへのメッセージ送信

```bash
docker compose exec kafka /opt/kafka/bin/kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic events
```

### 5. Kafkaトピックの確認

```bash
docker compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic events \
  --from-beginning
```

## 📁 ディレクトリ構成

```
flink-kafka-iceberg-lab/
├── docker-compose.yml      # Docker Compose設定
├── flink/
│   └── Dockerfile          # Flink + Iceberg + Kafka JARイメージ
├── sql/
│   └── init.sql            # SQL Client初期化（カタログ登録）
├── catalog-data/           # REST Catalogのメタデータ（SQLite）
├── warehouse/              # Icebergデータ
└── minio-data/             # MinIOデータ
```

## 🛠️ トラブルシューティング

### ジョブの確認・管理

```bash
# 実行中のジョブ一覧
docker compose exec jobmanager flink list

# ジョブのキャンセル
docker compose exec jobmanager flink cancel <job_id>
```

### ログの確認

```bash
# 全サービスのログ
docker compose logs -f

# 特定サービスのログ
docker compose logs -f jobmanager
docker compose logs -f kafka
```

### 環境のリセット

```bash
docker compose down -v
rm -rf catalog-data/*
rm -rf minio-data/*
rm -rf minio-data/.minio.sys
```

### Flink SQL Clientの終了

```sql
QUIT;
```

## 📚 参考資料

- [Apache Flink公式](https://flink.apache.org/)
- [Flink Kafka Connector](https://nightlies.apache.org/flink/flink-docs-release-1.18/docs/connectors/table/kafka/)
- [Flink Iceberg Connector](https://iceberg.apache.org/docs/latest/flink/)
- [Apache Kafka公式](https://kafka.apache.org/)

## ライセンス

MIT
