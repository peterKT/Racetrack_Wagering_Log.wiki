This little system is for all those horse racing fans who like to keep track of their wagering history and find spreadsheets woefully inadequate. With it, you simply click to select several wager parameters like the track, date, distance, type of wager and amount. Then enter the name of the horse and submit. The wager is now part of a permanent record that can be viewed anytime, with the view sortable on several key categories.

To set this up, copy the mysql_connect file into your /var directory and change the user name and password to match those with permissions on MySQL. Then copy index.html into /var/www along with the includes folder and the bets folder. Finally, create a new database called "bets" in MySQL. Bets needs five tables, as described in the next Wiki page. Most are very simple to set up and can be modified later whenever information needs to be added, removed, or changed.

Once the tables are populated, go to the Web-page text files and make the appropriate changes as described in the Wiki. Certain lists need to reflect the values entered into the database tables, replacing those currently displayed for example purposes. Finally, simply point your Web browser to localhost.

Note: Updated in January 2021 to accommodate two-horse wagers with a new submit_exotic_bet Web page and important changes on the other pages.

Note: Updated in August 2022 to fix the link in the menu for reviewing exotic bets and also add better comments to submit_bets.php.
