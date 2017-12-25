## Requirements

- database : etcd

For easy installation, the download link of etcd binary file is at: https://github.com/coreos/etcd/releases

You can just use the command followed to set up etcd service:
```shell
curl -L https://github.com/coreos/etcd/releases/download/v3.2.0/etcd-v3.2.0-linux-amd64.tar.gz -o $HOME/etcd-v3.2.0-linux-amd64.tar.gz
cd $HOME && tar xzvf etcd-v3.2.0-linux-amd64.tar.gz
cd etcd-v3.2.0-linux-amd64 && nohup ./etcd &>>etcd.log &
```

## Pre-configuration
Before you start, some configurations are required:
```shell
mkdir -p /etc/opensds && sudo cat > /etc/opensds/opensds.conf <<OPENSDS_GLOABL_CONFIG_DOC
[osdslet]
api_endpoint = localhost:50040
graceful = True
log_file = /var/log/opensds/osdslet.log
socket_order = inc

[osdsdock]
api_endpoint = localhost:50050
log_file = /var/log/opensds/osdsdock.log
# Enabled backend types, such as sample, ceph, cinder, etc.
enabled_backends = sample

[sample]
name = sample
description = Sample backend for testing
driver_name = default

[database]
# Enabled database types, such as etcd, mysql, fake, etc.
driver = etcd
endpoint = 127.0.0.1:2379,127.0.0.1:2380
OPENSDS_GLOABL_CONFIG_DOC
```

## OpenSDS Service Installation

If you are a lazy one, just like me, you probably want to do this:
```
docker run -it --net=host -v /etc/opensds:/etc/opensds opensdsio/opensds-controller:latest

docker run -d --net=host -v /etc/opensds:/etc/opensds opensdsio/opensds-dock:latest
```

If you are a smart guy, you probably need to configure your service ip and database endpoint:
```
docker run -it --net=host -v /etc/opensds:/etc/opensds opensdsio/opensds-controller:latest /usr/bin/osdslet --api-endpoint=127.0.0.1:50040 --db-endpoint=127.0.0.1:2379,127.0.0.1:2380

docker run -d --net=host -v /etc/opensds:/etc/opensds opensdsio/opensds-dock:latest /usr/bin/osdsdock --api-endpoint=127.0.0.1:50050 --db-endpoint=127.0.0.1:2379,127.0.0.1:2380
```

After this is done, just enjoy it!