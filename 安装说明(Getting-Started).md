## 部署方式

### 获取源码

```shell
$ git clone https://github.com/kezhenxu94/house-renting
$ cd house-renting
```

### 选择要扒取的城市(目前支持链家, 58 同城):

- 选择需要从链家扒取的城市:

打开 `crawler/house_renting/spider_settings/lianjia.py` 文件, 按照注释提示完成城市选择;

```python
# ...
# 只需要在这个列表中添加以下 available_cities 中的城市, 如果只需要扒取一个城市也需要使用一个括号包围, 如 (u'广州')
cities = (u'广州', u'北京')
# ...
```

- 选择需要从 58 同城扒取的城市:

打开 `crawler/house_renting/spider_settings/a58.py` 文件, 按照注释提示完成城市选择;

```python
# ...
# 只需要在这个列表中添加以下 available_cities 中的城市, 如果只需要扒取一个城市也需要使用一个括号包围, 如 (u'广州')
cities = (u'广州', u'北京')
# ...
```

### 启动服务

为了尽可能满足用户的真实需要和实际使用场景, 作者尽可能利用了各种技术手段来优化本爬虫;

为了方便用户使用该项目, 作者提供了部署本项目所需要用到的服务的 `docker-compose.yml` 文件, 但由于 Docker 本身的局限性, 导致在 Windows 非专业版上必须使用 Docker Toolbox 并因此带来了许多问题, 详细参考[这里](http://support.divio.com/local-development/docker/how-to-use-a-directory-outside-cusers-with-docker-toolbox-on-windowsdocker-for-windows);

如果你遇到这样的问题, 可以[在这里给提 Issue](https://github.com/kezhenxu94/house-renting/issues), 如果你遇到并自己解决了这样的问题, 欢迎[在这里提 Pull Request](https://github.com/kezhenxu94/house-renting/pulls)帮助优化该项目;

#### 使用 Docker (推荐)

作者使用的是 Mac Docker CE 版, 具体版本号为 `Version 18.03.1-ce-mac65 (24312)`;

```shell
$ docker-compose up --build -d
```

#### 手动部署 (不推荐)

- 安装 Elasticsearch 5.6.9 和 Kibana 5.6.9 并启动

在[此处](https://www.elastic.co/downloads/past-releases)下载并安装 Elasticsearch 和 Kibana; 

> 理论上更新的版本也适用于该项目;

- 安装 Redis 并启动

在[此处](https://redis.io/download)下载并安装 Redis;

- 在 `crawler/house_renting/settings.py` 文件中配置相关的主机和端口;

```python
# ES 节点, 可以配置多个节点(集群), 默认为 None, 不会存储到 ES
ELASTIC_HOSTS = [
    {'host': 'elastic', 'port': 9200},
]

REDIS_HOST = 'redis'  # 默认为 None, 不会去重
REDIS_PORT = 6379  # 默认 6379
```

- 安装 Python 依赖

```shell
$ cd crawler
$ pip install -r requirements.txt
```

- 启动爬虫

在不同的命令行窗口中启动需要扒取的网站爬虫

```shell
$ scrapy crawl douban # 扒取豆瓣
$ scrapy crawl lianjia # 扒取链家
$ scrapy crawl 58 # 扒取 58 同城
```