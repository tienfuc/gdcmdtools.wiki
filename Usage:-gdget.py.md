# Examples

* Download a file with Google Drive URL
> $ gdget.py "https://docs.google.com/spreadsheets/d/THE-FILE-ID/edit?usp=sharing"

* Download a file with file ID
> $ gdget.py THE-FILE-ID

* Download a Spreadsheet and convert the file to csv
> $ gdget.py THE-FILE-ID --export_format csv

* Save the downloaded file with new file name
> $ gdget.py THE-FILE-ID --save_as new.txt

* Down files associated with GAS project with FILE_ID to current directory
> $ gdget.py FILE_ID -f json 