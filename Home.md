Amz data analyzer

1. get all the asin numbers in one page (xiaofeng, done)

2. filter out sponsored links. We will need to traverse the <li> and read more about meta info
such as "sponsor", get that asin number filtered it out from the final result. (Xinge, pending)

2.5 Log4j and counterpart, see which one is better and use it in our code. (Xinge, pending)

3. create ProductItem object and add to the list.

4. how to construct the URL to navigate into each product page to get bsr, rating..etc.
For example,
URL: https://www.amazon.com/ZOMAKE-Waterproof-Lightweight-Packable-Backpack/dp/B01DNGEORW/ref=sr_1_1?ie=UTF8&qid=1484254464&sr=8-1-spons&keywords=daypack&psc=1

5. Hook mongo db and write data into it.