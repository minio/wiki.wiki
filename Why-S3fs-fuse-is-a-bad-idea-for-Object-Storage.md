s3fs-fuse is a utility that allows you to mount a S3 bucket as a local filesystem. It stands for S3 (Simple Storage Service) File System - FUSE (Filesystem in Userspace). It's an open-source project that leverages the FUSE (Filesystem in Userspace) interface to present a filesystem-like interface to S3.

Once an S3 bucket is mounted using s3fs-fuse, you can interact with the bucket as if it were a local filesystem. This means you can use regular file operations (like read, write, move, etc.) on files in your bucket. This sounds amazing and we can argue it simplify the application develeopment. But inherently object storage and filesystem have fundamental differences that will affect the s3 bucket mounted as filesystem. Below are some of the issues that ywe can encounter

1. **Performance**: S3 and other object storage systems were not designed to be used as a typical file system. As a result, the performance may not be as good as traditional file systems due to the inherent latency in making API calls to an object storage service. This is particularly noticeable with operations involving a large number of files, such as searching for a file or reading many small files.

2. **Semantics**: Object storage systems like S3 do not support certain file system operations (like appending to files) which can lead to unexpected behavior. Additionally, the semantics of moving, renaming, or deleting files may not always behave as expected due to the nature of S3.

3. **Data Integrity**: If multiple users or applications are accessing the same data through the filesystem interface, without proper handling or locking mechanisms, it could lead to data inconsistencies or corruption.

4. **Access Control**: If the S3 bucket is mounted to a system that is accessible by many users, those users might have access to the data within the bucket. If the permissions aren't properly set, this could inadvertently give individuals access to sensitive data.


## Examples

We will show some examples to see why there are implications. To get started we will use [this](https://data.cityofnewyork.us/api/views/t29m-gskq/rows.csv?accessType=DOWNLOAD) CSV file with is approx 10GB and has 112 rows.

Note: We will assume the s3fs-fuse is alreay installed and you have mounted one of the bucket from the object storage into your filesystem if not follow the instructions [here](https://github.com/s3fs-fuse/s3fs-fuse).

In the Examples we will assume the bucket name is `test-bucket` and the file name is `taxi-data.csv` is in `/home/user/` directory and s3fs-fuse bucket is mounted at `/home/user/test-bucket/`


### Copy Operation

Lets first try to copy the CSV file to our `test-bucket` using `mc` command

```bash
time mc cp /home/user/taxi-data.csv minio/test-bucket/taxi-data.csv
```

This shouldn't take lot of time and the file should be copied to our bucket. Now lets try to do the same with s3fs-fuse

```bash
time cp /home/user/taxi-data.csv /home/user/test-bucket/taxi-data.csv
```
Time it took during the testing

```bash
real	1m36.056s
user	0m14.507s
sys	0m31.891s
```


In my case I was only able to copy the file partially to the bucket and the operation failed with the following error

```
cp: error writing '/home/user/test-bucket/taxi-data.csv': Input/output error
cp: failed to close '/home/user/test-bucket/taxi-data.csv': Input/output error
```
After multiple tries it succeeded

```bash
real	5m3.661s
user	0m0.053s
sys	2m35.234s
```


### Pandas Example


Lets looks at a simple pandas example with both s3fs-fuse and python s3fs package and see the performnace impact


```python
import timeit
import os
import fsspec
import s3fs
import pandas as pd

# Write a dummy CSV file to test-bucket
df = pd.DataFrame({"column1": ["new_value1"], "column2": ["new_value2"]})
df.to_csv("s3://test-bucket/data/test-data.csv", index=False)


def process_s3():
    # add fsspec for pandas to use `s3://` path style and access S3 buckets directly
    fsspec.config.conf = {
      "s3":
      {
        "key": os.getenv("AWS_ACCESS_KEY_ID", "minioadmin"),
        "secret": os.getenv("AWS_SECRET_ACCESS_KEY", "minioadmin"),
        "client_kwargs": {
          "endpoint_url": os.getenv("S3_ENDPOINT", "https://play.min.io")
        }
      }
    }
    s3 = s3fs.S3FileSystem()
    for i in range(100):
        # Read the existing data
        print(i)
        df = pd.read_csv('s3://test-bucket/data/test-data.csv')
        # Append a new row
        new_df = pd.concat([df, pd.DataFrame([{"column1": f"value{i}", "column2": f"value{i}"}])], ignore_index=True)
        # Write the data back to the file
        new_df.to_csv('s3://test-bucket/data/test-data.csv', index=False)


execution_time = timeit.timeit(process_s3, number=1)
print(f"Execution time: {execution_time:.2f} seconds")
```
Time taken during the testing

```bash
Execution time: 8.54 seconds
```

Now let's try the same for the s3fs-fuse


```python
import timeit
import pandas as pd

# Write a dummy CSV file to test-bucket
df = pd.DataFrame({"column1": ["new_value1"], "column2": ["new_value2"]})
df.to_csv("s3://test-bucket/data/test-data.csv", index=False)


def process_s3fs():
    for i in range(100):
        # Read the existing data
        print(i)
        df = pd.read_csv('/home/user/test-bucket/data/test-data.csv')
        # Append a new row
        new_df = pd.concat([df, pd.DataFrame([{"column1": f"value{i}", "column2": f"value{i}"}])], ignore_index=True)
        # Write the data back to the file
        new_df.to_csv('/home/user/test-bucket/data/test-data.csv', index=False)


execution_time = timeit.timeit(process_s3fs, number=1)
print(f"Execution time: {execution_time:.2f} seconds")
```

Time taken during the testing

```bash
Execution time: 9.59 seconds
```


Above was a very simple example of constant reads and writes to s3 file. Imagine this performed concurrently by multiple clients the latency can grow dramatically.