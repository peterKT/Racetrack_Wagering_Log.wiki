You need to create a database called "bets". Then create five tables as described here:

* odds
* plays
* race_types
* tracks
* wagers

Most table are very simple and won't take long to fill up with needed information. Leave the ID fields alone. They are auto_increment fields that get populated automatically. These IDs are needed by the Web site to find the information you store in each table, but otherwise you can ignore any field that has "_id" in it. The largest table is wagers, but that one will be filled up via the Web submit form so it just needs to be created and left alone. I am assuming some basic MySQL database knowledge; you will be using simple insert statements like INSERT INTO table_name(field_name) VALUES('xxx'),('yyy'),('zzz').

Note: Some wager parameters (like race distance) are handled by the PHP submit_bets file. If you see a choice missing, you might need to add it to the choices made available in the Web-page file using a text editor. I think I covered all the most important choices but may have missed some.

Table: odds  
Description: When you record a wager, you will select the odds from the choices defined here.  
Data Entry: Fill up the odds field with likely odds of the wagers you will make using this style: 2:1, 3:1, 5:2 and so forth. When you get to larger odds like 10:1, 20:1, you  might want to start incrementing by larger amounts so the table is manageable size. You will need to select these odds from a drop-down list on a Web page so you won't want it to be too long. I suggest ending simply with the entry 'Higher' to
represent huge odds of more than 50:1. Also, you need to add one last value: 'None'. This will be used as a default value for combo bets
since we will skip recording the odds on those wagers. When finished, edit submit_bets.php and submit_exotic_bet.php. Enter the 
odds you have in this table along with their associated ID number, replacing the current values in submit_bets.php (just copy and paste this into submit_exotic_bet.php when finished).

    +---------+----------------------+------+-----+---------+----------------+    
    | Field   | Type                 | Null | Key | Default | Extra          |    
    +---------+----------------------+------+-----+---------+----------------+    
    | odds_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | odds    | varchar(8)           | NO   |     | Unknown |                |    
    +---------+----------------------+------+-----+---------+----------------+    

Table: plays  
Description: Describes the wager by amount and type.  
Data Entry: Enter all the kinds of wagers you are likely to make in this style: $2 Win, $5 Win, $10 Win, $5 Win/Place, $2 Exacta and so forth. This system is not designed for wagers involving more than two horses. Again, take these text strings and their associated ID
values and overwrite the examples found in submit_bets.php and submit_exotic_bet.php. The ID numbers will be automatically generated
so when done entering wager descriptions, just do a SELECT * FROM plays to display the assigned IDs.

    +-----------+----------------------+------+-----+---------+----------------+    
    | Field     | Type                 | Null | Key | Default | Extra          |    
    +-----------+----------------------+------+-----+---------+----------------+    
    | play_id   | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | play_type | varchar(18)          | NO   |     | NULL    |                |    
    +-----------+----------------------+------+-----+---------+----------------+     

Table: race_types  
Description: Short description of race category  
Data Entry: Describe different race conditions as simply as possible. MSW (for maiden races), NW1 (for non-winners other than maiden), Grade 1 Stake, Grade 2 Stake, Minor Stake (for listed events), etc. For UK racing, I use notation like 'Handicap Class 3', 'Novice', and so forth.
Consult the PICK RACE TYPE section of submit_bets.php to see the text strings to enter and the order of entry. When done, there should
be exactly 16 records with race_type_id 1 being 'MSW' and race_type_id 16 'Novice'.   

    +--------------+----------------------+------+-----+---------+----------------+    
    | Field        | Type                 | Null | Key | Default | Extra          |    
    +--------------+----------------------+------+-----+---------+----------------+    
    | race_type_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | race_type    | varchar(20)          | NO   |     | NULL    |                |    
    +--------------+----------------------+------+-----+---------+----------------+    

Table: tracks  
Description: Name of race tracks you wager at  
Data Entry: Belmont, Saratoga, Santa Anita, etc. Once again, when done, go to submit_bets.php and replace the list
of tracks with those defined in this table. The track_id will be auto-generated. From that point on, the drop down-list
from the Web page will be able to pull the correct track name from this table using its ID.  Don't forget to copy and paste
this into submit_exotic_bet.php as well.

    +----------+----------------------+------+-----+---------+----------------+    
    | Field    | Type                 | Null | Key | Default | Extra          |    
    +----------+----------------------+------+-----+---------+----------------+    
    | track_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | track    | varchar(24)          | NO   |     | NULL    |                |    
    +----------+----------------------+------+-----+---------+----------------+    

Table: wagers  
Description: Will be populated from the Web submit form, so just set it up and leave it empty.
Data Entry: None required except for the default value for odds_id. This should specify the ID
associated with the value 'None' from the odds table.
 

      +----------+----------------------+------+-----+---------+----------------+ 
      |   Field | Type                 | Null | Key | Default | Extra           |    
      +----------`+----------------------+-----+-----+---------+----------------+  
      | bet_id   | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |  
      | date     | varchar(28)          | NO   |     | NULL    |                |  
      | race_no  | smallint(4) unsigned | NO   |     | NULL    |                |  
      | track_id | smallint(4) unsigned | NO   |     | NULL    |                |  
      | distance | varchar(18)          | NO   |     | NULL    |                |  
      | surface  | varchar(12)          | NO   |     | NULL    |                |  
      | type     | varchar(24)          | NO   |     | NULL    |                |  
      | horse    | varchar(24)          | NO   |     | NULL    |                |  
      | odds_id  | smallint(4) unsigned | NO   |     | 23      |                |  
      | play_id  | smallint(4) unsigned | NO   |     | NULL    |                |  
      | finish   | smallint(4) unsigned | NO   |     | NULL    |                |
      | horse2   | varchar(24) unsigned | NO   |     | None    |                |
      | finish2  | smallint(4) unsighed | NO   |     | 0       |                |
      +----------+----------------------+------+-----+---------+----------------+ 
