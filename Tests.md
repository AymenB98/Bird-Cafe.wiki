# Unit Tests

Unit tests were utilised to assess the code that had been written for this project. The following files were written to perform these tests on individual modules of the code: 

* _twitter_upload_test.py_ (100% coverage)
* _index_tests.php_ (67.31% Coverage)

![image](https://user-images.githubusercontent.com/60265156/115162912-199e1700-a09e-11eb-8a47-59ae6b84ead2.png)

* _DriverTests.cpp_

Although the aim was to have as high a coverage result as possible, this was not always possible since, in the case of _index.php_, the code would not compile in the event of certain UDP socket failures, so the lines that addressed these could not be covered.

PHPUnit was used to perform the unit tests for the PHP script written for the web page. The Python module _unittest_ was used to perform the unit test for the Python script.

https://phpunit.de/ 

https://docs.python.org/3/library/unittest.html

Tests for the drivers and neural network were run using the gtest testing framework and passed with a 100% success rate

<img width="267" alt="testPassBirdCafe" src="https://user-images.githubusercontent.com/69791092/115161285-c1aee280-a094-11eb-8bfa-71ccf3ff3e1a.PNG">

https://github.com/google/googletest

# Full Integration Tests
Aside from using unit tests to prevent bugs from finding their way into the code, the team also had to perform an extensive set of tests which tested how all of the modules worked together in the final product. In order to obtain qualitative results, the code had to be run with all of the modules integrated together. For these runs, the end result had to be known so that the success of the test could be reported. For example, several runs of the code were carried out without anything in front of the camera. After that, the code was executed several times with a toy bird in front of the camera. It is worth noting that, as mentioned in the latency analysis section, the code could not be performed too often with the toy bird in front of the camera due to the rate limits associated with the Twitter API (https://developer.twitter.com/en/docs/rate-limits).

# In Situ Tests
A simple test rig was created from household objects to position the pi, camera, ultrasonic sensor, and battery together on a platform which birds could land on. Although it was a simple test rig it had to provide adequate protection to the electrical components both from birds and from the wind and rain.  

![PXL_20210413_150259646](https://user-images.githubusercontent.com/69791092/115158953-af2eac00-a088-11eb-87f2-c7056d774f31.jpg)

The rig was positioned outside and stayed there without incident over multiple sessions, ranging from 2-6 hours. The system was found to consume little power when running and only used around half of its 10,000mAh battery in a 6hr session.

![PXL_20210413_164717077](https://user-images.githubusercontent.com/69791092/115159156-a8546900-a089-11eb-9a73-1a0763f29d04.jpg)

Test photos were taken outside using the dummy pigeon to check how the camera responded to outdoor light-levels as well as to test how the ultrasonic sensor ran in the noisier outdoor environment. The tests were successful and a clear photo was produced, in which the neural network could identify a bird and uploaded the photo to Twitter.


![birdTweet](https://user-images.githubusercontent.com/69791092/115159913-780ec980-a08d-11eb-9458-67dfeb4e5e4e.jpeg)

