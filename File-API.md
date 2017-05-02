## Download a file
**GET /documents/:docid/:fileid/:revision/:filename:.+}** <br>
**GET /documents/:id/files?filename={filename}&revision={fileRevision}&id={fileId}** <br>


Response<br>
```
Content-Type: "application/octet-stream" <br>
Content-Disposition: attachment; filename="{filename}"
```