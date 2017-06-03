## Configuring the Cluster File System

With the system comes a OCFS2 drive. A few nodes has already been configured on the server (can be seen in `/etc/ocfs2/cluster.conf`). These are configured for the SoftBASE environment.

To configure this to your own environment, remove existing SoftBASE nodes, example:

``` 
o2cb remove-node SoftBASEcluster sbsv12l6master
```

To add your own nodes (all servers that need the file system):

```
o2cb add-node --ip 10.0.3.100 --port 7777 SoftBASEcluster sbsv12l6master
```

Make sure that the cluster configuration is similar on all servers to avoid common errors.