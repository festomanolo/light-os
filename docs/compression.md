# Light OS — File Compression and Archiving

## tar (most common on Linux)

```bash
# Create a compressed archive
tar czf archive.tar.gz /path/to/files      # gzip
tar cJf archive.tar.xz /path/to/files     # xz (slower, smaller)
tar cjf archive.tar.bz2 /path/to/files    # bzip2

# Extract
tar xzf archive.tar.gz                    # gzip
tar xJf archive.tar.xz                    # xz
tar xjf archive.tar.bz2                   # bzip2

# List contents
tar tzf archive.tar.gz

# Extract to a specific directory
tar xzf archive.tar.gz -C /tmp/extract/
```

## gzip / gunzip

```bash
gzip file.txt          # creates file.txt.gz, removes original
gzip -k file.txt       # keep original
gunzip file.txt.gz

# Check compression ratio
gzip -l archive.tar.gz
```

## xz

```bash
xz file.txt            # creates file.txt.xz
xz -k file.txt         # keep original
unxz file.txt.xz

# Maximum compression (slower)
xz -9 file.txt
```

## zip (cross-platform)

```bash
# Create
zip -r archive.zip /path/to/files

# Extract
unzip archive.zip
unzip archive.zip -d /tmp/extract/

# List contents
unzip -l archive.zip
```

## 7z (install via module)

```bash
7z a archive.7z /path/to/files
7z e archive.7z -o/tmp/extract/
7z l archive.7z
```

## SquashFS (.xzm Porteus modules)

```bash
# Create a SquashFS image (Porteus module)
mksquashfs /path/to/files module.xzm -comp xz -no-progress

# Mount (read-only)
mount -t squashfs module.xzm /mnt/module -o loop

# Contents (without mounting)
unsquashfs -l module.xzm
```
