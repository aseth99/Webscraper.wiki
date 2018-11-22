> [FoodIngredientsFirstWebscraper](https://github.com/aseth99/Webscraper/tree/master/FoodIngredientsFirstWebscraper) folder contains the file that successfully scraped this website for news and stored as a csv: https://www.foodingredientsfirst.com/news/category/dairy.html


Uses beautiful soup to get data into lxml, then uses specific tags for articles (found by examining html of page) to get all of those objects in a list. Then opens excel sheet, makes columns, then use tags/titles of those tags and the findNext function to print this text in appropriate column.