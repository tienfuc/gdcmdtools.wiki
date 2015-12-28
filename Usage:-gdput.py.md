# Examples

### Upload photo.jpg to Google Drive without changing the format
> $ gdput.py photo.jpg  

### Upload a csv file to Google Drive as Spreadsheet
> $ gdput.py sample.csv -t ss

### Upload a csv file to Google Drive as Fusion Table
> $ gdput.py sample.csv -t ft

### Upload a csv to Drive as fusion table with geocoding the latitude longitude data according to the address
> $ gdput.py sample.csv -t ft --ft_location_column address --ft_latlng_column latlng

### Upload a text file and set the file public-read
> $ gdput.py -p anyone reader me samples/sample.txt  

### Upload a GAS project
> $ gdput.py -t gas gas_project.json