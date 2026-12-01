### Documentation
- [HTCF Storage](https://htcf.github.io/docs/storage/)
- [RIS Storage](https://washu.atlassian.net/wiki/spaces/RUD/overview)
  
### Raw Data
- Backup raw data files to long-term storage.
- Add README to raw data folder containing link to relevant Lab Archives pages.

### Processed Data
- Consider outputting intermediate data to a seperate temp folder and backup or touch these files as needed.
  - If you need to keep files on scratch for longer than 30 days, use the following command periodically. Update `/scratch/path` to relect the path to the directory containing the files you want to retain. This will update the timestamp to keep files from being deleted by the auto-cleanup policy:
```
find /scratch/path -type f -mtime +1 -exec touch {} \;
```
- After processing, delete large intermediate files that can be re-generated. 
- Retain log files, preferably in the same folder as the finalized results.
- Regularly backup results to long-term storage using scheduled Globus transfers.

### Check size of files
```
du -sh /path/to/project_directory/
```

### Routinely backup data

Use [automated Globus transfers](https://github.com/dbaldridge-lab/htcf/blob/main/globus.md) to regularly backup the results to long term storage.


### Data Compression
Do not decompress .gz files unless absolutely necessary. Most bioinformatic tools accept gzipped files as input.

Use zcat if you need to view compressed files.
```
zcat example.fastq.gz | head
```

Be mindful that compressing/decompressing large files is I/O intensive.

