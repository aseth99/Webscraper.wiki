Contains the python file that scrapes data from https://www.boerderij.nl

Uses beautiful soup to get data into lxml, then uses specific tags for articles (found by examining html of page) to get all of those objects in a list. Then opens excel sheet, makes columns, then use tags/titles of those tags and the findNext function to print this text in appropriate column.