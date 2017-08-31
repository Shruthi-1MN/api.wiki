[TOC]

## Requirements
- Golang
```
wget https://storage.googleapis.com/golang/go1.7.6.linux-amd64.tar.gz
tar xvf go1.7.6.linux-amd64.tar.gz -C /usr/local/
mkdir -p $HOME/gopath/src
mkdir -p $HOME/gopath/bin
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/gopath/bin' >> /etc/profile
echo 'export GOPATH=$HOME/gopath' >> /etc/profile
source /etc/profile
go version
```
- Clustering : etcd

For easy installation, the download link of etcd binary file is at: https://github.com/coreos/etcd/releases

You can just use the command followed to set up etcd service:
```
curl -L  https://github.com/coreos/etcd/releases/download/v2.0.0-rc.1/etcd-v2.0.0-rc.1-linux-amd64.tar.gz -o etcd-v2.0.0-rc.1-linux-amd64.tar.gz
tar xzvf etcd-v2.0.0-rc.1-linux-amd64.tar.gz
cd etcd-v2.0.0-rc.1-linux-amd64
./etcd
```

## Pre-configuration
Before you start, some configurations are required:
- dock (backend) info: (saved in ```dock.json```)
```json
[
	{
		"id": "076454a8-65da-11e7-9a65-5f5d9b935b9f",
		"name": "ups-plugin",
		"description": "ups backend service",
		"endpoint": "127.0.0.1",
		"driverName": "default",
		"parameters": {
			"thinProvision": "false",
			"highAvailability": "true"
		}
	}
]
```
- pool info: (saved in ```pool.json```)
```json
[
	{
		"id": "80287bf8-66de-11e7-b031-f3b0af1675ba",
		"name": "ups-pool",
		"description": "ups pool1",
		"storageType": "block",
		"dockId": "076454a8-65da-11e7-9a65-5f5d9b935b9f",
		"totalCapacity": 200,
		"freeCapacity": 200,
		"parameters": {
			"thinProvision": "false",
			"highAvailability": "true"
		}
	}
]
```
NOTICE that these two files should be stored in ```/etc/opensds``` directory:
```
mkdir -p /etc/opensds
mv dock.json /etc/opensds && mv pool.json /etc/opensds
```
After that, create a directory for logging:
```
mkdir -p /var/log/opensds/
```

## OpenSDS Service Installation

If you are a lazy one, just like me, you probably want to do this:
```
docker run -it --net=host -v /var/log/opensds:/var/log/opensds leonwanghui/opensds-controller:test

docker run -d --net=host -v /var/log/opensds:/var/log/opensds -v /etc/opensds:/etc/opensds leonwanghui/opensds-dock:test
```

If you are a smart guy, you probably need to configure your service ip and database endpoint:
```
docker run -it --net=host -v /var/log/opensds:/var/log/opensds leonwanghui/opensds-controller:test /usr/bin/osdslet --api-endpoint=127.0.0.1:50040 --db-endpoint=127.0.0.1:2379,127.0.0.1:2380 --osdsletlog-file=/var/log/opensds/osdslet.log

docker run -d --net=host -v /var/log/opensds:/var/log/opensds -v /etc/opensds:/etc/opensds leonwanghui/opensds-dock:test /usr/bin/osdsdock --api-endpoint=127.0.0.1:50050 --db-endpoint=127.0.0.1:2379,127.0.0.1:2380 --osdsletlog-file=/var/log/opensds/osdsdock.log
```

After this is done, just enjoy it!