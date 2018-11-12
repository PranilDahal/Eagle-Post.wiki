## ACM Social Media Project REST API information:


GET - `http://localhost:8080/SSU/all` - Returns all the SSU objects that are in the database. ALL OF THEM.


***

GET - `http://localhost:8080/SSU/{ssuId}` - Returns 1 SSU object with the specific `{ssuId}`. 
Example(http://localhost:8080/SSU/1)  

**EACH SSU HAS THE FOLLOWING JSON STRUCTURE**

    
{
        
        "ssuid": "1",

        "title": "John's 21st Birthday",

        "description": "The oldest classical Greek and Latin writing had little or no space between words and could be written in boustrophedon (alternating directions). Over time, text direction (left to right) became standardized, and word dividers and terminal punctuation became common. The first way to divide sentences into groups was the original paragraphos, similar to an underscore at the beginning of the new group",

        "dateposted": "2012-01-01",

        "id": "1"

   }


***

POST - `http://localhost:8080/SSU/SSU` - Create a new SSU and update to database. 
1. **Returns** the new **auto-generated unique ssuId** of the new SSU.
2. The SSU must in the following JSON format: 

The unique ID is automatically generated. `date_posted` must be `yyyy-MM-dd` format.

{
	
        "title": "Testing POST Request",

	"description": "HELLO You haven't created any collections yet. Postman Collections let you group related requests, 
             making them easier to access and run.",

	"dateposted": "2018-12-08"


}

***

POST http://localhost:8080/who/humansignin

POST http://localhost:8080/who/humansignup

DELETE http://localhost:8080/SSU/{ssuId}

GET http://localhost:8080/SSU/byuser/{userid}

GET http://localhost:8080/userdata/accountsettings/{userid}

{

        "Description" : "Gets user data except for the password"

        "First Name : " "fname"
        "Last Name : "lname"
        "CIN" : "cin"
        "Phone Number:" "phoneNumber"
        "Birth Date" : "birthDate"
        "Email Address" : "emailAddress"
        "Secret Code" : "secretCode"
        "User ID" : "userID"
        "User Name" : "userName"

  }

GET http://localhost:8080/userdata/publique/{userid}
