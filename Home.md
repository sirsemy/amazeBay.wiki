# The working of this application.

This is a database handle demo with random data as Amazon and eBay database simulation.

## Parameters:
  Programming language: Java 7, Java 8
  Database: MySQL 5.3+
  I used the properties.ini file for the stream settings.
  Important notice that the connection contents maybe not up to date.
  
## Working:
First the program get data from a database table in JSON format. It's in a JSON REST API, here:

[https://my.api.mockaroo.com/listing?key=63304c70](https://my.api.mockaroo.com/listing?key=63304c70)
The data change dynamically

Beside this the API works with three sidetable:

[https://my.api.mockaroo.com/location?key=63304c70](https://my.api.mockaroo.com/location?key=63304c70) 

[https://my.api.mockaroo.com/listingStatus?key=63304c70](https://my.api.mockaroo.com/listingStatus?key=63304c70)

[https://my.api.mockaroo.com/marketplace?key=63304c70](https://my.api.mockaroo.com/marketplace?key=63304c70)

These tables are static.

I planned the database and I used enums for two joining rows in 'listing' table. That's why I dropped out the 'listingStatus' and 'marketplace' tables. The result is in properDate.sql in the project root.

After download Json REST API, the AmazeBayReaderWriter.java load the datas into an ArrayList according to the Listing class.
I used the MyCustomDeserializer class for the deserialization to parse the date field.

The array filtered by the ListingValidator class according to the next validation list:
* id UUID, not null
* title not null
* description not null
* location_id not null, reference to location table
* listing_price not null, >0, decimals: 2
* currency not null, length: 3
* quantity not null, >0
* listing_status not null, reference to listing status table
* marketplace not null, reference to marketplace table
* owner_email_address not null, valid email address format

The invalid lines goes into importLog.csv, where the first column is the 'id', the second is the 'marketplace' and the last is the wrong column's name.
The AmazeBayReaderWriter class upload the planned database with the whole valid list.
And there is a database query according to the next criterias:
* Total listing count
* Total eBay listing count
* Total eBay listing price
* Average eBay listing price
* Total Amazon listing count
* Total Amazon listing price
* Average Amazon listing price
* Best lister email address
* Monthly reports:
   * Total eBay listing count per month
   * Total eBay listing price per month
   * Average eBay listing price per month
   * Average Amazon listing price per month
   * Total Amazon listing count per month
   * Total Amazon listing price per month
   * Best lister email address of the month

The report was readed to the report.json file in json format. For this purpose I created the MonthlyQuery auxiliary class.

Finally the application uploaded the created report file to FTP.
!!!Check if the FTPpassword is the same in the properties.ini as here: [https://dlptest.com/ftp-test/](https://dlptest.com/ftp-test/)

Next to this there are proper Test classes and files for the testing. And I created an own Exception class to handle the throwed exceptions.
***
