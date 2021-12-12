## higlass-manage

Viewing a dataset without moving to data directory:

```
higlass-manage start --media-dir my_media_dir
higlass-manage ingest --no-upload file.mcool
```

Note that `my_media_dir` needs to be a full path and not a relative one.