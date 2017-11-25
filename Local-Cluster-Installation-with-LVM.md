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