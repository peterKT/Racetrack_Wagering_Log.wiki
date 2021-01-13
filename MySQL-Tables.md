You need to create a database called "bets". Then create five tables as described here:

* odds
* plays
* race_types
* tracks
* wagers

The wagers table has significant changes as of January 2021 to accommodate simple two-horse wagers. Two new columns are added (horse2
and finish2), each with a default value so MySQL does not complain if an entry is submitted for one-horse wagers that don't make use of
these fields. The odds_id value 23 should actually match an entry in your odds table that says 'Unknown' or something similar. That is, you
need to create a odds entry 'Unknown', make a note of its odds ID, and enter that value here. This allows for the fact that with exotic
combination bets, the odds table would have to be huge to represent likely odds and the subsequent drop-down list for these values
much to cumbersome. So let's just forget about specify exact odds for combo bets and use the 'Unknown' substitute.

Also, the fields for horse2 and finish2 are new and require default values so MySQL doesn't complain when they are left out of
form submissions for simple one-horse wagers. Horse2 is a text value: 'None'. Finish2 is an integer: 0. 

Most are very simple and won't take long to fill up with needed information. Leave the ID fields alone. They are auto_increment fields that get populated automatically. These IDs are needed by the Web site to find the information you store in each table, but otherwise you can ignore any field that has "_id" in it. The largest table is wagers, but that one will be filled up via the Web submit form so it just needs to be created and left alone. I am assuming some basic MySQL database knowledge; you will be using simple insert statements like INSERT INTO table_name(field_name) VALUES('xxx'),('yyy'),('zzz').

Note: Some wager parameters (like race distance) are handled by the PHP submit_bets file. If you see a choice missing, you might need to add it to the choices made available in the text using a text editor. I think I covered all the most important choices but may have missed some.

Table: odds  
Description: When you record a wager, you will select the odds from the choices saved here.  
Data Entry: Fill up the odds field with likely odds of the wagers you will make using this style: 2:1, 3:1, 5:2 and so forth. When you get to larger odds like 10:1, 20:1, you  might want to start incrementing by larger amounts so the table is manageable size. You will need to select these odds from a drop-down list on a Web page so you won't want it to be too long.  

    +---------+----------------------+------+-----+---------+----------------+    
    | Field   | Type                 | Null | Key | Default | Extra          |    
    +---------+----------------------+------+-----+---------+----------------+    
    | odds_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | odds    | varchar(8)           | NO   |     | Unknown |                |    
    +---------+----------------------+------+-----+---------+----------------+    

Table: plays  
Description: Describes the wager by amount and type.  
Data Entry: Enter all the kinds of wagers you are likely to make in this style: $2 Win, $5 Win, $10 Win, $5 Win/Place, $2 Exacta and so forth. This system is not designed for wagers involving more than two horses.  

    +-----------+----------------------+------+-----+---------+----------------+    
    | Field     | Type                 | Null | Key | Default | Extra          |    
    +-----------+----------------------+------+-----+---------+----------------+    
    | play_id   | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | play_type | varchar(18)          | NO   |     | NULL    |                |    
    +-----------+----------------------+------+-----+---------+----------------+     

Table: race_types  
Description: Short description of race category  
Data Entry: Describe different race conditions as simply as possible. MSW (for maiden races), NW1 (for non-winners other than maiden), Grade 1 Stake, Grade 2 Stake, Minor Stake (for listed events), etc. For UK racing, I use notation like 'Handicap Class 3', 'Novice', and so forth.    

    +--------------+----------------------+------+-----+---------+----------------+    
    | Field        | Type                 | Null | Key | Default | Extra          |    
    +--------------+----------------------+------+-----+---------+----------------+    
    | race_type_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | race_type    | varchar(20)          | NO   |     | NULL    |                |    
    +--------------+----------------------+------+-----+---------+----------------+    

Table: tracks  
Description: Name of race tracks you wager at  
Data Entry: Belmont, Saratoga, Santa Anita, etc.  

    +----------+----------------------+------+-----+---------+----------------+    
    | Field    | Type                 | Null | Key | Default | Extra          |    
    +----------+----------------------+------+-----+---------+----------------+    
    | track_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |    
    | track    | varchar(24)          | NO   |     | NULL    |                |    
    +----------+----------------------+------+-----+---------+----------------+    

Table: wagers  
Description: Will be populated from the Web submit form, so just set it up and leave it empty.
Data Entry: None required.  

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
      | odds_id  | smallint(4) unsigned | 23   |     | NULL    |                |  
      | play_id  | smallint(4) unsigned | NO   |     | NULL    |                |  
      | finish   | smallint(4) unsigned | NO   |     | NULL    |                |
      | horse2   | varchar(24) unsigned | NO   |     | None    |                |
      | finish2  | smallint(4) unsighed | NO   |     | 0       |                |
      +----------+----------------------+------+-----+---------+----------------+ 
