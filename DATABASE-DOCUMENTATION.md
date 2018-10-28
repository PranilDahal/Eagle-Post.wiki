### SSU TABLE:

**Table name:** `ssu`

**Columns:**

* `ssuid` - int(11) - Auto_Increment
* `likes` - int(11)
* `userid` - int(11) - NOT NULL
* `title` - TEXT
* `description `- TEXT
* `dateposted `- DATE

**Primary Key** - `ssuid`

**Foreign Key** - `userid` - The user that created this specific SSU

**Example Insert Statement:**

`insert into ssu (likes, userid, title, description, dateposted) values (5, 1, "John's 21st Birthday", "The oldest classical Greek and Latin writing had little or no space between words and could be written in boustrophedon (alternating directions). Over time, text direction (left to right) became standardized, and word dividers and terminal punctuation became common. The first way to divide sentences into groups was the original paragraphos, similar to an underscore at the beginning of the new group", '2012-01-01');`

***

### HUMAN USER TABLE:

**Table name:** `users`

**Columns:**

* `userid` - int(11) - Auto_Increment
* `firstname` - TEXT
* `lastname` - TEXT
* `username` - TEXT
* `pswd` - TEXT
* `cin` - TEXT
* `phonenumber` - TEXT
* `emailaddress` - TEXT
* `birthday` - DATE
* `scretcode` - TEXT

**Primary Key** - `userid`

**Example Insert Statement:**

`insert into users (firstname, lastname, username, pswd, cin, phonenumber, emailaddress, birthday, secretcode) values ("Justin","Ramer","jRamer22","password1234","123456789","626-223-2232","jramer@yahoo.com",'1995-01-01',"Ramer is a gamer");`
