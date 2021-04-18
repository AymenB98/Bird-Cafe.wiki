Unit tests were utilised to assess the code that had been written for this project. The following files were written to perform these tests on individual modules of the code: 

* _twitter_upload_test.py_ (100% coverage)
* _index_tests.php_ (67.31% Coverage)

Although the aim was to have as high a coverage result as possible, this was not always possible since, in the case of _index.php_, the code would not compile in the event of certain UDP socket failures, so the lines that addressed these could not be covered.

PHPUnit was used to perform the unit tests for the PHP script written for the web page. The Python module _unittest_ was used to perform the unit test for the Python script.

https://phpunit.de/ 

https://docs.python.org/3/library/unittest.html