Welcome to the csv-transmogrifier wiki!

v1 features
* column drag and drop reorder
* merge columns (concat)
* column renaming

future features
* exporting to JSON
* reusable, persistent workflows
* splitting columns
* order data by any column

possible workflow format:
```
[
    {
       "event": "moveColumn",
       "version": 1,
       "parameters": [0, 1]
    }
]
```

components:
* jquery 2
* jquery ui
* bootstrap 4
* papa parse <http://papaparse.com/>

note: anofod = *absolutely no outside food or drinks*

----

**Sample Data**:

FirstName,LastName,Title,ReportsTo.Email,Birthdate,Description
Tom,Jones,Senior Director,buyer@salesforcesample.com,1940-06-07Z,"Self-described as ""the top"" branding guru on the West Coast"
Ian,Dury,Chief Imagineer,cto@salesforcesample.com,,"World-renowned expert in fuzzy logic design. 
Influential in technology purchases."