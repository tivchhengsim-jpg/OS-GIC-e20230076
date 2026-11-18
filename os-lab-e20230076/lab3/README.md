# OS Lab 3 — Wildcards, Hard Links and Symbolic Links

Student Name: TIV Chhengsim  
Student ID: e20230076  
Lab: OS Lab 3

---

## 1. Objectives

The objectives of this lab are:

1. Understand how Bash wildcards select filenames.
2. Understand the difference between hard links and symbolic links.
3. Use inode numbers to identify hard links.
4. Observe the behavior of links when a file is renamed.
5. Repair a broken symbolic link using a relative path.

## 2. Personal Lab Values

The following values were assigned by oslab values lab3:

| Variable | Value |
|---|---|
| name | lemon |
| tag | backup |
| v1 | 300 |
| v2 | 356 |

## 3. Core 1 — Wildcards

### Commands Used

name=lemon

{
    printf '<%s>\n' notes/*.txt
    printf '<%s>\n' notes/"$name"?.txt
    printf '<%s>\n' 'notes/*.txt'
} | tee evidence/wildcards.txt

### Results

<notes/lemon12.txt>
<notes/lemon1.txt>
<notes/lemon2.txt>
<notes/lemon1.txt>
<notes/lemon2.txt>
<notes/*.txt>

### Explanation

- *.txt matches filenames ending in .txt, except hidden files such as .lemon.txt.
- lemon?.txt matches filenames containing exactly one character between lemon and .txt.
- 'notes/*.txt' is quoted, preventing wildcard expansion.
- lemon.log is excluded because its extension is not .txt.

Evidence: evidence/wildcards.txt

## 4. Core 2 — Hard Links and Symbolic Links

### 4.1 Creating Links

The original file, lemon.txt, contained:

version 300

Two links were created:

ln links/lemon.txt links/lemon-hard.txt
ln -s lemon.txt links/lemon-soft.txt

The original file and hard link shared the same inode number:

18743813

The symbolic link had its own inode and stored the relative target lemon.txt.

### 4.2 Before Renaming

Both links successfully read:

version 300

The hard link referred to the original inode, while the symbolic link followed the stored filename.

### 4.3 After Renaming

The original file was renamed:

mv -- links/lemon.txt links/lemon-backup.txt

Results:

- lemon-backup.txt contained version 300.
- lemon-hard.txt still contained version 300.
- lemon-soft.txt failed with No such file or directory.

The hard link remained valid because renaming the original filename did not remove its inode.

The symbolic link became dangling because its stored target, lemon.txt, no longer existed.

### 4.4 Creating a New File with the Old Name

A new file was created:

printf 'version 356\n' > links/lemon.txt

Results:

| Filename | Content |
|---|---|
| lemon.txt | version 356 |
| lemon-backup.txt | version 300 |
| lemon-hard.txt | version 300 |
| lemon-soft.txt | version 356 |

### Observation

The symbolic link started working again after a new file was created with the old name. However, it now read version 356, rather than the original data.

This demonstrates that a symbolic link follows a pathname, while a hard link refers to an inode.

Evidence: evidence/links.txt and evidence/replacement.txt

## 5. Core 3 — Repairing the Symbolic Link

The symbolic link was repaired using:

rm -- links/lemon-soft.txt
ln -s lemon-backup.txt links/lemon-soft.txt

### Verification

readlink links/lemon-soft.txt
cat links/lemon-soft.txt

Output:

lemon-backup.txt
version 300

The repaired symbolic link once again accessed the original report.

### Decision

I used a relative target because it remains valid when the entire directory is moved while preserving its internal structure. An absolute target could break if the directory were moved to another location.

Evidence: evidence/links.txt

## 6. Live Checkpoint

The checkpoint used a separate case named cp-silver.

### File Structure

cp-silver/
├── rocket-backup.txt
└── links/
    ├── hard.txt
    ├── first.txt
    └── second.txt

The original report was renamed from rocket.txt to rocket-backup.txt.

### Link Behavior

- hard.txt continued to read the original data.
- first.txt initially became dangling after the rename.
- second.txt could not read the data because it depended on first.txt.

### Repair

The symbolic link was repaired using:

rm -- links/first.txt
ln -s ../rocket-backup.txt links/first.txt

# OS Lab 3 — Wildcards, Hard Links and Symbolic Links

Student Name: TIV Chhengsim  
Student ID: e20230076  
Lab: OS Lab 3

---

## 1. Objectives

The objectives of this lab are:

1. Understand how Bash wildcards select filenames.
2. Understand the difference between hard links and symbolic links.
3. Use inode numbers to identify hard links.
4. Observe the behavior of links when a file is renamed.
5. Repair a broken symbolic link using a relative path.

## 2. Personal Lab Values

The following values were assigned by oslab values lab3:

| Variable | Value |
|---|---|
| name | lemon |
| tag | backup |
| v1 | 300 |
| v2 | 356 |

## 3. Core 1 — Wildcards

### Commands Used

name=lemon

{
    printf '<%s>\n' notes/*.txt
    printf '<%s>\n' notes/"$name"?.txt
    printf '<%s>\n' 'notes/*.txt'
} | tee evidence/wildcards.txt

### Results

<notes/lemon12.txt>
<notes/lemon1.txt>
<notes/lemon2.txt>
<notes/lemon1.txt>
<notes/lemon2.txt>
<notes/*.txt>

### Explanation

- *.txt matches filenames ending in .txt, except hidden files such as .lemon.txt.
- lemon?.txt matches filenames containing exactly one character between lemon and .txt.
- 'notes/*.txt' is quoted, preventing wildcard expansion.
- lemon.log is excluded because its extension is not .txt.

Evidence: evidence/wildcards.txt

## 4. Core 2 — Hard Links and Symbolic Links

### 4.1 Creating Links

The original file, lemon.txt, contained:

version 300

Two links were created:

ln links/lemon.txt links/lemon-hard.txt
ln -s lemon.txt links/lemon-soft.txt

The original file and hard link shared the same inode number:

18743813

The symbolic link had its own inode and stored the relative target lemon.txt.

### 4.2 Before Renaming

Both links successfully read:

version 300

The hard link referred to the original inode, while the symbolic link followed the stored filename.

### 4.3 After Renaming

The original file was renamed:

mv -- links/lemon.txt links/lemon-backup.txt

Results:

- lemon-backup.txt contained version 300.
- lemon-hard.txt still contained version 300.
- lemon-soft.txt failed with No such file or directory.

The hard link remained valid because renaming the original filename did not remove its inode.

The symbolic link became dangling because its stored target, lemon.txt, no longer existed.

### 4.4 Creating a New File with the Old Name

A new file was created:

printf 'version 356\n' > links/lemon.txt

Results:

| Filename | Content |
|---|---|
| lemon.txt | version 356 |
| lemon-backup.txt | version 300 |
| lemon-hard.txt | version 300 |
| lemon-soft.txt | version 356 |

### Observation

The symbolic link started working again after a new file was created with the old name. However, it now read version 356, rather than the original data.

This demonstrates that a symbolic link follows a pathname, while a hard link refers to an inode.

Evidence: evidence/links.txt and evidence/replacement.txt

## 5. Core 3 — Repairing the Symbolic Link

The symbolic link was repaired using:

rm -- links/lemon-soft.txt
ln -s lemon-backup.txt links/lemon-soft.txt

### Verification

readlink links/lemon-soft.txt
cat links/lemon-soft.txt

Output:

lemon-backup.txt
version 300

The repaired symbolic link once again accessed the original report.

### Decision

I used a relative target because it remains valid when the entire directory is moved while preserving its internal structure. An absolute target could break if the directory were moved to another location.

Evidence: evidence/links.txt

## 6. Live Checkpoint

The checkpoint used a separate case named cp-silver.

### File Structure

cp-silver/
├── rocket-backup.txt
└── links/
    ├── hard.txt
    ├── first.txt
    └── second.txt

The original report was renamed from rocket.txt to rocket-backup.txt.

### Link Behavior

- hard.txt continued to read the original data.
- first.txt initially became dangling after the rename.
- second.txt could not read the data because it depended on first.txt.

### Repair

The symbolic link was repaired using:

rm -- links/first.txt
ln -s ../rocket-backup.txt links/first.txt
