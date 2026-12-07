--- 
Description: Create a single dummy user in the database 

allowed-tools: Read, Bash(python3:*)
--- 

Read database/db.py to understand the user table
schema and the get_db() helper. 

Then write and run a Python script using Bash that: Remember that Don't create save any script to generating seed-data. I expect only the data should be added in the database. (I don't want to maintain the codebase of enerating random seed-data) 

1. Generates a realistic random India user using your 
    own knowledge of common Indian names across regions:
    - Name: a realistic INdian first + last name 
    - Email: derived from the name with a random 2-3 digit 
        number suffix (e.g rahul.sharma9@gmail.com)
    - Password: "password@123" hashed with werkzeug's
        generate_password_hash 
    - created_at: current datetime 

2. checks if the generated email already exists in the
    user table. If it does, regenerate until unique. 

3. Inserts the user into the database using the same 
    get_db() pattern found in db.py. 


4. Prints confirmation: 
    - id 
    - name
    - email 
