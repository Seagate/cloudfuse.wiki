The Cloudfuse configuration file is the main way to configure options for Cloudfuse. 

 ### The Pipeline
Each configuration file must contain a pipeline section that defines the components that will be used in the pipelines.

The available components are as follows in the following order of priority:
  - libfuse
  - stream
  - block_cache
  - file_cache
  - attr_cache
  - azstorage
  - s3storage

Every pipeline will contain libfuse, which is interfaces with the FUSE filesystem.

Then you should select one of stream, block_cache, and file_cache. Each of these components cannot coexist with the others so only one can be used. file_cache should be used when you are doing write heavy workloads, or if you are reading many small files that can be stored on your local disk. The file_cache component will cache reads and writes to the cache to improve access times on the same files. The stream component should be used when you are doing read heavy workloads that involve large files that are too large that they cannot be downloaded. Stream will only read part of the file requested so it improves read performance, especially on large files.

Please see the [base configuration file](https://github.com/Seagate/cloudfuse/blob/main/setup/baseConfig.yaml) for a list of all settings and a brief explanation of each setting.