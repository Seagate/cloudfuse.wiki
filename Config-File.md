The Cloudfuse configuration file is the main way to configure options for Cloudfuse. 

## The Pipeline
Each configuration file must contain a pipeline section that defines the components that will be used in the pipelines.

The available components are as follows in the following order of priority:
  - `libfuse`
  - `stream`
  - `block_cache`
  - `file_cache`
  - `attr_cache`
  - `azstorage`
  - `s3storage`

Every pipeline will contain `libfuse`, which is interfaces with the FUSE filesystem.

Each pipeline should also have either `stream`, `block_cache`, or `file_cache`. Each of these components cannot coexist with the others so only one can be used. `file_cache` should be used when you are doing write heavy workloads, or if you are reading many small files that can be stored on your local disk. 

The `file_cache` component will cache reads and writes to improve future access times on the same files. See [here](https://github.com/Seagate/cloudfuse/wiki/File-Cache) to see how to configure the `file_cache` component.

The `stream` component should be used when you are doing read heavy workloads that involve large files. Stream will only read part of the file requested so it improves read performance, especially on large files. See [here](https://github.com/Seagate/cloudfuse/wiki/Streaming) to see how to configure the `stream` component.

The `block_cache` component should be used when doing read-only workloads and is similar to `stream`, but caches its reads so future reads of the same part of a file are faster.

Each pipeline should contains 'attr_cache' which caches file and directory attributes to improve performance of the filesystem.

Each pipeline should contain either `azstorage` for Azure storage or `s3storage` for S3 storage. See [Azure storage configuration](https://github.com/Seagate/cloudfuse/wiki/Azure-Storage-Configuration) for information about configuring Azure storage or [S3 storage configuration]( See [Azure storage configuration](https://github.com/Seagate/cloudfuse/wiki/S3-Storage-Configuration) for information about configuring S3 storage.

Read the [logging documentation](https://github.com/Seagate/cloudfuse/wiki/Logging) for information about setting up logging in the configuration file.

Read the [health monitor documentation](https://github.com/Seagate/cloudfuse/wiki/Health-Monitor) for information about setting up the health monitor in the configuration file.

Please see the [base configuration file](https://github.com/Seagate/cloudfuse/blob/main/setup/baseConfig.yaml) for a list of all settings and a brief explanation of each setting.