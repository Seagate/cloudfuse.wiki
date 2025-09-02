# Configuration File

Cloudfuse is configured with a YAML file. The file controls the components that run in the pipeline, component options (cache, streaming, storage backends, etc.), and global settings such as logging and health monitoring.

- Start from the base configuration for all available options and defaults:
  https://github.com/Seagate/cloudfuse/blob/main/setup/baseConfig.yaml

## The Pipeline and Components

Each configuration file must contain a pipeline section that defines the components that will be used in the pipelines. A pipeline is an ordered set of components. Order matters and must follow priority from highest to lowest:

- `libfuse`
- `stream`
- `block_cache`
- `file_cache`
- `attr_cache`
- `s3storage`
- `azstorage`

You should follow the guide below for the component section.

### Guidance:

- `libfuse` is required in every pipeline. It connects Cloudfuse to the OS filesystem (FUSE).
- Choose exactly one data access layer (these components are mutually exclusive):
  - `file_cache`
  - `block_cache`
  - `stream`
- `attr_cache` should be included to cache file and directory attributes and speed up metadata operations.
- Choose exactly one storage backend:
  - `s3storage` (for S3-compatible clouds)
    - See [S3 storage configuration](https://github.com/Seagate/cloudfuse/wiki/S3-Storage-Configuration) for information about configuring S3 storage.
  - `azstorage` (for Azure Blob Storage / Data Lake Storage Gen2)
    - See [Azure storage configuration](https://github.com/Seagate/cloudfuse/wiki/Azure-Storage-Configuration) for information about configuring Azure storage.

### Which data layer should I pick?
  - `file_cache`
    - Best for write-heavy workloads and workloads with lots of small files.
    - Caches reads and writes to local disk for faster repeated access.
    - Use when you want a durable local cache and better write performance.
    - See the [File Cache guide](https://github.com/Seagate/cloudfuse/wiki/File-Cache) to configure `file_cache`.
  - `block_cache`
    - Best for read-heavy workloads with small or large files.
    - Fetches only the ranges you read, reducing I/O and latency for partial reads.
    - Caches reads and writes in memory or local disk for faster repeated access.
    - Use when you want high performance reads with quick access to repeated blocks.
    - See the [Block cache guide](https://github.com/Seagate/cloudfuse/wiki/Block_Cache) to configure `block_cache`.
  - `stream`
    - Best for read-heavy access to large objects.
    - Fetches only the ranges you read, reducing I/O and latency for partial reads.
    - Not ideal for write-heavy workloads.
    - See the [Streaming guide](https://github.com/Seagate/cloudfuse/wiki/Streaming) to configure `stream`.

### Example:

For example, to use file caching with S3 storage you would have the following in your configuration file.

```yaml
components:
  - libfuse
  - file_cache
  - attr_cache
  - s3storage
```

Or to use streaming with Azure storage you would have the following in your configuration file.

```yaml
components:
  - libfuse
  - stream
  - attr_cache
  - azstorage
```

## Other Options

Read the [logging documentation](https://github.com/Seagate/cloudfuse/wiki/Logging) for information about setting up logging in the configuration file.

Read the [health monitor documentation](https://github.com/Seagate/cloudfuse/wiki/Health-Monitor) for information about setting up the health monitor in the configuration file.

Please see the [base configuration file](https://github.com/Seagate/cloudfuse/blob/main/setup/baseConfig.yaml) for a list of all settings and a brief explanation of each setting.

## Sample Configuration Files

The following are some sample configuration files to help get you started.

- [Sample file cache config with S3 storage](https://github.com/Seagate/cloudfuse/blob/main/sample_configs/sampleFileCacheConfigS3.yaml)
- [Sample streaming config with S3 storage](https://github.com/Seagate/cloudfuse/blob/main/sample_configs/sampleStreamingConfigS3.yaml)
- [Sample file cache config with Azure storage using keys](https://github.com/Seagate/cloudfuse/blob/main/sample_configs/sampleFileCacheConfigAzure.yaml)
- [Sample file cache config with Azure storage using SAS](https://github.com/Seagate/cloudfuse/blob/main/sample_configs/sampleFileCacheWithSASConfigAzure.yaml)
- [Sample streaming config with Azure storage](https://github.com/Seagate/cloudfuse/blob/main/sample_configs/sampleStreamingConfigAzure.yaml)
