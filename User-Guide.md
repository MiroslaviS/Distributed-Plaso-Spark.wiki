Plasospark is controlled by Webservice via Rest API. The API is available at `localhost:5000` in docker container (for build see [installation guide](https://github.com/MiroslaviS/Distributed-Plaso-Spark/wiki/Installation-guide)).

# Command-line interface (CLI)
All API endpoints can be accessed with provided shell scripts located in `Distributed-Plaso-Spark/scripts/`. These scripts are used to transfer local storage files into HDFS distributed storage and to start extraction with Plaso extractors.
([curl](https://curl.se/) is required by the CLI scripts)

* `./list_hdfs.sh` - List all files located inside HDFS storage
* `./list_local.sh` - List all files located inside Plasospark before uploading to HDFS
* `./delete_hdfs.sh` - Delete all files from HDFS storage
* `./upload_file.sh path/to/uploading/file` - Upload given zip file to Sparkplaso storage
* `./upload_hdfs.sh` - Stores the uploaded files in Sparkplaso storage into HDFS storage
* `./extract.sh [path-to-plaso-output-file] [formatter-type] [plaso-arguments] [number-of-partitions]` - Start the extraction on files stored in HDFS storage 

Example of how to upload files to HDFS and start extraction:
```
# Delete HDFS before starting new extraction
./delete_hdfs.sh 

# Upload files for extraction. Zip file contains all files for extraction. Files from zip will be unpacked inside Sparkplaso storage
./upload_file.sh tests/test_multi1.zip

# Check preprocessed files before uploading into HDFS
./list_local.sh

# Upload preprocessed files into HDFS storage
./upload_hdfs.sh

# Check uploaded files in HDFS storage
./list_hdfs.sh

#Start the extraction 
./extract.sh "/output.plaso" "json" "[\"--parsers\",\"!rplog\",\"--single-process\",\"--debug\"]" "500" 
```

# Rest API 
By default (defined in docker-compose.yml) the Webservice Rest API is running at http://localhost:5000. The following API operations are available:
* `POST /extract` - Start the extraction with defined parameters in request body 
* `POST /upload/files` - Upload multiple files to Plasospark local storage and preprocess uploaded files. 
  * `[form-data] files[]` - Files are send in files body parameter as form-data
* ` POST /upload/file` - Upload single file to Plasospark local storage and preprocess uploaded file.
  * `[form-data] file` - File is send in body parameter as form-data
* `GET /upload/hdfs` - Upload the preprocessed files into HDFS storage
* `DELETE /delete/hdfs` - Delete all files from HDFS storage
* `GET /list/hdfs` - List all files stored in HDFS storage
* `GET /list/local` - List all files stored in Plasospark local storage

Curl Example of **/upload/files** operation
```
curl --location 'localhost:5000/upload/files'  --form 'files[]=@"/path/to/file"'
``` 

Curl example of **/extract** operation
```
curl --location 'localhost:5000/extract' \
--header 'Content-Type: application/json' \
--data '{
    "output_file": "/output.plaso",
    "formatter": "json",
    "plaso_args": "[\"--debug\", \"--single-process\", \"--parsers\", \"!rplog\"]",
    "partitions": 500
}'
```

Postman collection is available in project repository with all operations and described parameters.  