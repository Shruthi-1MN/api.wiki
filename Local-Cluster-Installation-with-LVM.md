Here is a tutorial guiding users and new contributors to get familiar with [OpenSDS](https://github.com/opensds/opensds) by installing a simple local cluster and manage lvm device.

## Prepare
Before you start, please make sure you have all stuffs below ready:
- Ubuntu environment (suggest v16.04+).
- More than 30GB remaining disk.
- Make sure have access to the Internet.
- Some tools (```git```, ```docker```) prepared.

## Step by Step Installation
### Bootstrap
Firstly, you need to download [bootstrap](https://github.com/opensds/opensds/blob/development/script/cluster/bootstrap.sh) script and run it locally with root access.
If there is no error report, you'll have all dependency packages installed.

### Config the configuration file, you can refer to the following configuration
```conf
[osdsdock]
enabled_backends = lvm

[lvm]
name = lvm
description = LVM Test
driver_name = lvm
config_path = /etc/opensds/driver/lvm.yaml
```
If you want to test ceph driver,you should config the ```/etc/opensds/driver/lvm.yaml``` too, you can refer to the following configuration:
```yaml
pool:
  "vg001":
    diskType: SSD
    iops: 1000
    bandwidth: 1000
    AZ: default
```

The configuration process would be as follows:(```Suppose you are under opensds root directory```)
```
vim examples/opensds.conf (modify sample opensds config file)
vim examples/driver/lvm.yaml (modify sample lvm backend config file)
sudo mkdir -p /etc/opensds/driver
cp examples/opensds.conf /etc/opensds/
cp examples/driver/lvm.yaml /etc/opensds/driver/
```

### Run all services in one command!
Don't be surprised, you could do it in one command:
```
script/cluster/opesds-lvm.sh
```

## Testing
### Create a default profile firstly.
```
curl -X POST "http://localhost:50040/v1alpha/profiles" -H "Content-Type: application/json" -d '{"name": "default", "description": "default policy", "extra": {}}'
```

### Create a volume.
```
curl -X POST "http://localhost:50040/v1alpha/block/volumes" -H "Content-Type: application/json" -d '{"name": "test001", "description": "this is a test", "size": 1, "profileId": ""}'
```

### List all volumes.
```
curl http://localhost:50040/v1alpha/block/volumes| python -m json.tool
```

### Delete the volume.
```
curl -X DELETE "http://localhost:50040/v1alpha/block/volumes/volume_id" -H "Content-Type: application/json"
```

Hope you could enjoy it, and more suggestions are welcomed!