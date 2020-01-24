
# Amazon Seller Dashboard & Data
Listed below are all of the functions that are currently implemented and working.

## Instagram Function:
This function is used to gather the **Follower Count, Following Count and Post Count**<br>

## Amazon Seller Function:
This function is used to gather the **Monthly Sales and Weekly Sales from Amazon**<br>

## MailChimp Function:
This function only returns one value, which is the **Email Subscriber Count**<br>

## facebook Function:
This function also has a single return value which is the **Facebook Like Count**<br>

## GetDatabase Function:
This function connects to my SQL database and returns all the current data from it in a list.

## InsertDatabase Function:
This function connects to the database and 4 input parameters for Instagram, Facebook, Amazon and MailChimp. It first cleans the data and then inserts it. <br>
The sale values have been distorted for privacy reasons.
![](https://pbs.twimg.com/media/EPDrweUWAAE5caO?format=png&name=small)

## DisplayGraphs Function:
Builds a bar graph to visually display the data from the database. <br>

## makeMapFunction:
This function takes in downloaded Amazon Sales data. The data needs to be cleaned and<br>
organized before we import it into our custom Google map.<br>
![](https://pbs.twimg.com/media/EPDrKLvXkAAjTv4?format=jpg&name=large)
