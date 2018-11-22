[API](https://github.com/aseth99/Webscraper/tree/master/API) folder contains my first scraping files from discog and twitter

Started learning about APIs and how to extract data from them. Started by learning about generating keys and tokens. 

Started by learning about discogs and how to pull json data files on specific artists based on instructions here: https://www.discogs.com/developers/#page:authentication,header:authentication-discogs-auth-flow

Moved over to twitter and made a developer account. Learnt about storing keys, tokens in environment variables, and using .gitignore to keep those files secure and not upload them into github. 

Once I started figuring out basic twitter scraping I was able to scrape my home timeline, then learnt how to scrape specific users tweets. 

(Twitter limits us to scraping the last week of data from home feed, or 800, not sure whats the order of operations are there, and then limits us to scraping the last 3200 tweets per person. There are also rate limits to scraping, so I'll have to figure out what that is, havent encountered any errors in casual scraping though). 

Learnt how to scrape specified user tweets, and store them into json or jsonl files (json l files store each json object into one line, not entirely sure of benefits)

Then spent a while trying to figure out how to turn json files into csv files (older Boerderij and FoodIngredients projects were different, as we were using and converting lxml data into csv files, now we are working with JSON). Simple enough to turn one JSON object into csv, but encountered errors as there were a lot of JSON objects in one file. Coudlnt figure out how to take advantage of JSONL files, as I'm guessing splitting them into separate lines is exactly for this purpose (easier to extract data). Ended up loading all json files into an array (using a loop to append each json object individually, probably inefficient code, can optimize here), then iterate through the json array and print appropriate data into a csv file.  

https://www.youtube.com/watch?v=rMoecnpofc4&index=15&list=PLmcBskOCOOFW1SNrz6_yzCEKGvh65wYb9
used this video a lot to help mine the data 