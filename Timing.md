This project's main focus was its real-time responsiveness, so it was important for the team to quantitatively assess the timing of the code and how it related to its application. 

The web code has been integrated with the bird classification code and the following timing results were found for each module:

| Code Module | Bird Classifier (C++) | UDP Transmit (C++) | Twitter Upload of Plain Text (Python) | Twitter Upload of Image (PHP) |
|-------------|-----------------------|--------------------|---------------------------------------|-------------------------------|
| Time (ms)   | 104                   | 95                 | 979                                   | 737                           |

As you can see, the Python code runs far slower than the code in PHP even though it is doing far less work just uploading plain text. Because of this, the decision was made to move to Python, even though the speed difference was not critical to the application. 

This will be updated as other parts of the code are integrated and assessed.