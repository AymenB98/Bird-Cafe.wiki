This project's main focus was its real-time responsiveness, so it was important for the team to quantitatively assess the timing of the code and how it related to its application. Before starting this analysis, it was important for the team to classify what kind of real-time system we were making. This classification was based on the definition of real-time systems which can be found in [1]. They define two categories for real-time systems: critical real-time systems and non-critical real-time systems (also referred to as hard and soft real-time systems, respectively) [1]. 

A hard real-time system is one in which the failure to execute code within a set deadline(s) results in total failure of the system, whereas a soft real-time system can still be considered successful even if it sometimes misses deadlines [1][2]. Hard real-time systems tend to be safety-critical, such as airbags, whereas soft real-time systems are not safety related [1][2]. With these definitions, it was clear that we were designing a soft real-time system. If a bird lands, the image is captured and classified, and the Tweet misses the deadline by 2s, the user will not be effected by this. They will still get the full benefit of the product and would likely not notice the delay since it would take there Twitter app time to refresh their timeline anyway.  

Log files were created so that the team could run a lot of tests and get a good data set to study. First, the team performed several tests consecutively when there was no bird in front of the camera. This test was performed 141 times and all of the C++ code modules had a 100% success rate for meeting their deadlines. The same was done to test the latency of the PHP script which was compiled every time a user refreshes the web page. Due to this being reliant on a wireless connection, the latency results were less consistent than the other code but it still never missed its deadline.

In order to test the latency of the Twitter script, a toy bird had to be placed at the bird feeder. Less samples had to be taken for this test because of the rate limits associated with the Twitter API (more information on this can be found at https://developer.twitter.com/en/docs/rate-limits). The tests with the bird in front of the camera were performed 86 times and a 98.9% success rate was recorded. 

The deadlines established for each individual module of the code can be seen in the table below:

| Code Module  | US Sensor Detecting Object (C++) | Camera Taking Photo When Object is Detected (C++) | UDP Transmit (C++) | Web Page (PHP)          |
|--------------|----------------------------------|---------------------------------------------------|--------------------|-------------------------|
| Time (s)     | 1.5                              | 1                                                 |0.5                 |0.5                      |
| Success Rate | 100%                             | 100%                                              |100%                |100%                     |

| Code Module  | Twitter Upload (Python) |
|--------------|-------------------------|
| Time (s)     | 7                       |
| Success Rate | 98.9%                   |


![image](https://user-images.githubusercontent.com/60265156/115122804-cb134e80-9fb1-11eb-8e2f-4d3e643127b8.png)
![image](https://user-images.githubusercontent.com/60265156/115122776-9c957380-9fb1-11eb-88f4-5dc0b1fae5c3.png)
![image](https://user-images.githubusercontent.com/60265156/115124251-23018380-9fb9-11eb-9bf0-959929a1a595.png)
![image](https://user-images.githubusercontent.com/60265156/115123530-580bd700-9fb5-11eb-985a-7a17369c1880.png)
![image](https://user-images.githubusercontent.com/60265156/115129962-feba9c80-9fe2-11eb-9e7d-08d948635435.png)

## Bibliography:

[1]: A. M. Zambrano, X. Calderón, S. Jaramillo, O. M. Zambrano, M. Esteve, and C.Palau, “3 - community early warning systems,” in _Wireless Public Safety Networks 3_, D. Câmaraand and N. Nikaein, Eds., Elsevier, 2017, pp.39–66, ISBN:978­1­78548­053­9. DOI: https://doi.org/10.1016/B978-1-78548-053-9.50003-2 
[Online]. Available: https://www.sciencedirect.com/science/article/pii/B9781785480539500032, [Accessed: 11.04.2021].

[2]: D. Abbott, “Chapter 17 ­ linux and real­time,” in _Linux for Embedded and Real­Time Applications (Fourth Edition)_, D. Abbott, Ed., Fourth Edition, Newnes, 2018, pp. 257–270, ISBN: 978­0­12­811277­9. DOI: https://doi.org/10.1016/B978-0-12-811277-9.00017-1. [Online]. Available: https://www.sciencedirect.com/science/article/pii/B9780128112779000171, [Accessed: 11.04.2021].