Amz data analyzer

1. get all the asin numbers in one page (xiaofeng, done)

2. filter out sponsored links. We will need to traverse the <li> and read more about meta info
such as "sponsor", get that asin number filtered it out from the final result. (Xinge, done)

3. Log4j and counterpart, see which one is better and use it in our code. (Xinge, Jan 13th, done)

4. Get each product URL, images urls (Xinge, Jan 13th, done)

5. Get images URL (xiaofeng, pending)

6. create ProductItem object and add to the list. (Xinge, Jan 13th, done)

7. navigate into each product page to get bsr, rating..etc. (Xinge, Jan 13th, done)
For example,
URL: https://www.amazon.com/ZOMAKE-Waterproof-Lightweight-Packable-Backpack/dp/B01DNGEORW/ref=sr_1_1?ie=UTF8&qid=1484254464&sr=8-1-spons&keywords=daypack&psc=1

8. Write logger formatted data into log file. (Xinge, Jan 18th, done)

9. Hook mongo db and write data into it. (Xingge,Jan 18)
SQL, NOSQL (mongodb, cassendra)
MySQL(SQL DBMS), oracle(DBMS)

10. In the main thread, write a random function to return 1-3 representing secs to pause, and let the thread thread to pause for random seconds (1-3) seconds.

11. In the startService() call, make a boolean variable that is Synchronized, and move all the code from main() into the startService() call. After one iteration, make sure it will sleep randomly described in step 10. Let main() method call startService().


12. how to handle ip ban?
change IP, how to do it automatically?

13. what is the qid parameter? how to use it? what is the sr? 

https://www.amazon.com/ZOMAKE-Waterproof-Lightweight-Packable-Backpack/dp/B01DNGEORW/ref=sr_1_1?ie=UTF8&qid=1484254464&sr=8-1-spons&keywords=daypack&psc=1