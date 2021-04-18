# Unit Tests

Unit tests were utilised to assess the code that had been written for this project. The following files were written to perform these tests on individual modules of the code: 

* _twitter_upload_test.py_ (100% coverage)
* _index_tests.php_ (67.31% Coverage)

Although the aim was to have as high a coverage result as possible, this was not always possible since, in the case of _index.php_, the code would not compile in the event of certain UDP socket failures, so the lines that addressed these could not be covered.

PHPUnit was used to perform the unit tests for the PHP script written for the web page. The Python module _unittest_ was used to perform the unit test for the Python script.

https://phpunit.de/ 

https://docs.python.org/3/library/unittest.html

# Full Integration Tests
Aside from using unit tests to prevent bugs from finding their way into the code, the team also had to perform an extensive set of tests which tested how all of the modules worked together in the final product. In order to obtain qualitative results, the code had to be run with all of the modules integrated together. For these runs, the end result had to be known so that the success of the test could be reported. For example, several runs of the code were carried out without anything in front of the camera. After that, the code was executed several times with a toy bird in front of the camera. It is worth noting that, as mentioned in the latency analysis section, the code could not be performed too often with the toy bird in front of the camera due to the rate limits associated with the Twitter API (https://developer.twitter.com/en/docs/rate-limits).
