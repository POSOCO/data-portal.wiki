## Tutorial Speech

Welcome to this short guide on Constituent Data Entry Portal

We have a list of constituents who can be authenticated by their usernames and passwords

Each constituent is assigned a set of keys that he has to enter for reporting purpose

For example let us take ntpc

We have  assigned the following keys to this constituent

When he logs in, he can enter the key values which will be stores in a MYSQL database

He can also see his historical data by changing the date

Now let us login as SASAN

For states, since the data requirement is more we have a file upload shortcut, that  works with the daily reports sent the state SLDC which will reduce the manual entry work

For now let us login as mseb

The way this works will be explained later along with some recommendations from our side

Let us login as cpccv

I have made a csv template for the ire details entry. So lets check that out

If we find csv template uneasy to work with, we can use excel template and overwrite the csv template and upload that template

Since the data is now stored in a database, we can create reports and do statistical analysis on the constituent data also


## Speech 2
1. Welcome to the demo video of constituent data portal
2. In this app the constituents can login and enter the data daily according to our data requirements
3. The user details are stored in a MySQL table as shown. So they can login and logout
4. Once the user logs in, he can see the data that has to be entered by him
5. The data that has to be entered by the user can be configured by logging in as the admin
6. Now let us login as NTPC
7. The date by default is yesterday date
8. The details can be checked by changing the date
9. Now let us login as a constituent, say mseb
10. The data requirement from states is more, so we created a shortcut to read the csv files sent by the state SLDCs
11. Now let us login as a RTAMC Vadodara.
12. He has send the inter regional lines data, so we have also created an excel format for this
13. Now that we are able to store data in MYSQL database using this webapp, we can use the data from this database to create useful things like reports, trends etc
14. This ends the demo part of this webapp
15. The web app is created using a node js server and a MYSQL database