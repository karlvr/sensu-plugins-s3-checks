
[![Bonsai Asset Badge](https://img.shields.io/badge/Bonsai-Download%20Me-brightgreen.svg?colorB=89C967&logo=sensu)](https://bonsai.sensu.io/assets/karlvr/sensu-plugins-s3-checks)

# Sensu Go S3 Checks Plugin

Table of Contents

- [Overview](#overview)
- [Usage examples](#usage-examples)
- [Configuration](#configuration)
  - [Asset registration](#asset-registration)
- [Publishing](#publishing)

## Overview

This plugin is architecture independent; it will run on Intel and ARM machines.

## Usage examples

`check-s3-age.sh` checks the age and size of each file that `aws s3 ls` lists at a URL. It needs `AWS_ACCESS_KEY_ID`,
`AWS_SECRET_ACCESS_KEY` and `AWS_REGION`. Ages are in seconds, and sizes are in bytes. Without `-w` and `-c`, it warns
when a file is older than 26 hours, and is critical when a file is older than 48 hours.

```shell
check-s3-age.sh -W 28000000000 -C 25000000000 s3://bucket/db/current/
```

With `-n`, it checks only the newest file, such as the latest of a folder of dated backups:

```shell
check-s3-age.sh -n -w 691200 -c 864000 s3://bucket/db/archive/backup-
```

## Configuration

### Asset Registration

Assets are the best way to make use of this plugin. If you're not using an asset, please consider doing so! If you're using sensuctl 5.13 or later, you can use the following command to add the asset: 

`sensuctl asset add karlvr/sensu-plugins-s3-checks`

If you're using an earlier version of sensuctl, you can find the asset on the [Bonsai Asset Index](https://bonsai.sensu.io/assets/karlvr/sensu-plugins-s3-checks).

## Publishing

1. Tag and push the current commit with the next release version.
2. Run `make` in order to create the release assets in the `dist` folder.
3. Create a new Release on GitHub from the tag, and attach the files from the `dist` folder to the release.
