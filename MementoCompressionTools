## ZIP

| Description | Command |
|------------|----------|
| Compress a folder into a zip file | `zip -r archive.zip folder/` |
| Compress multiple files | `zip archive.zip file1 file2` |
| Compress while excluding certain files | `zip -r archive.zip folder/ -x "*.log"` |
| Unzip a file | `unzip archive.zip` |
| Test the integrity of a zip file | `unzip -t archive.zip` |
| List the contents of a zip file | `unzip -l archive.zip` |

---

## TAR / TAR.GZ / TAR.BZ2

| Description | Command |
|------------|----------|
| Create a `.tar` archive | `tar -cvf archive.tar folder/` |
| Create a `.tar.gz` compressed archive | `tar -czvf archive.tar.gz folder/` |
| Create a `.tar.bz2` compressed archive | `tar -cjvf archive.tar.bz2 folder/` |
| Extract a `.tar` archive | `tar -xvf archive.tar` |
| Extract a `.tar.gz` archive | `tar -xzvf archive.tar.gz` |
| Extract a `.tar.bz2` archive | `tar -xjvf archive.tar.bz2` |
| List the contents of a tar archive | `tar -tvf archive.tar` |
| Compress while excluding a file/folder | `tar -czvf archive.tar.gz folder/ --exclude="*.log"` |

---

## Tar options reminder

- `c` : create an archive  
- `x` : extract an archive  
- `v` : verbose mode (shows processed files)  
- `f` : specify the archive file  
- `z` : gzip compression  
- `j` : bzip2 compression  

---

## GUNZIP

| Description | Command |
|------------|----------|
| Decompress a `.gz` file | `gunzip file.gz` |
| Decompress and keep the original `.gz` file | `gunzip -k file.gz` |
| Decompress multiple `.gz` files | `gunzip *.gz` |
| Test integrity of a `.gz` file | `gunzip -t file.gz` |
| Decompress to stdout (keep original file) | `gunzip -c file.gz > output` |

---

## Reminder: gzip/gunzip options

- `-k` : keep original file  
- `-c` : write output to stdout  
- `-t` : test compressed file integrity  
- `-v` : verbose mode  