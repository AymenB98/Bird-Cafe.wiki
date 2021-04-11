This project's main focus was its real-time responsiveness, so it was important for the team to quantitatively assess the timing of the code and how it related to its application. Before starting this analysis, it was important for the team to classify what kind of real-time system we were making. This classification was based on the definition of real-time systems which can be found in [1]. They define two categories for real-time systems: critical real-time systems and non-critical real-time systems (also referred to as hard and soft real-time systems, respectively) [1]. 

A hard real-time system is one in which the failure to execute code within a set deadline(s) results in total failure of the system, whereas a soft real-time system can still be considered successful even if it sometimes misses deadlines [1][2]. Hard real-time systems tend to be safety-critical, such as airbags, whereas soft real-time systems are not safety related [1][2]. With these definitions, it was clear that we were designing a soft real-time system. If a bird lands, the image is captured and classified, and the Tweet misses the deadline by 2s, the user will not be effected by this. They will still get the full benefit of the product and would likely not notice the delay since it would take there Twitter app time to refresh their timeline anyway.  

In order to perform real-time analysis, we had to carefully establish deadlines which dictated how long we want each module of the code to take. This was quite a flexible process since it is a soft real-time system. 




The web code has been integrated with the bird classification code and the following timing results were found for each module:

| Code Module | Bird Classifier (C++) | UDP Transmit (C++) | Twitter Upload of Plain Text (Python) | Twitter Upload of Image (PHP) |
|-------------|-----------------------|--------------------|---------------------------------------|-------------------------------|
| Time (ms)   | 104                   | 95                 | 979                                   | 737                           |

As you can see, the Python code runs far slower than the code in PHP even though it is doing far less work just uploading plain text. Because of this, the decision was made to move to Python, even though the speed difference was not critical to the application. 

This will be updated as other parts of the code are integrated and assessed.

## Bibliography:

[1]: A. M. Zambrano, X. Calderón, S. Jaramillo, O. M. Zambrano, M. Esteve, and C.Palau, “3 - community early warning systems,” in _Wireless Public Safety Networks 3_, D. Câmaraand and N. Nikaein, Eds., Elsevier, 2017, pp.39–66, ISBN:978­1­78548­053­9. DOI: https://doi.org/10.1016/B978-1-78548-053-9.50003-2 
[Online]. Available: https://www.sciencedirect.com/science/article/pii/B9781785480539500032, [Accessed: 11.04.2021].

[2]: D. Abbott, “Chapter 17 ­ linux and real­time,” in _Linux for Embedded and Real­Time Applications (Fourth Edition)_, D. Abbott, Ed., Fourth Edition, Newnes, 2018, pp. 257–270, ISBN: 978­0­12­811277­9. DOI: https://doi.org/10.1016/B978-0-12-811277-9.00017-1. [Online]. Available: https://www.sciencedirect.com/science/article/pii/B9780128112779000171, [Accessed: 11.04.2021].