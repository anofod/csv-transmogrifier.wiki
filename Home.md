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