# Admin - judging management
## Bulk import hacks
Go to "bulk import hacks" and copy-and-paste your csv file from devpost here. Make sure you don't include the header column.
![image](https://user-images.githubusercontent.com/1689183/51650798-7998c800-1f3e-11e9-9f3f-261e18eb75bf.png)

Table is a numeric attribute and stored in the "_id" column of the database. It auto-increments and cannot be changed.

## View hacks
![image](https://user-images.githubusercontent.com/1689183/51650970-13f90b80-1f3f-11e9-873b-6200c27e7573.png)

## Create judges
Make sure you create judges only using the "Bulk create users" functionality. If you do it directly through Cognito, a corresponding "Judge" entry in the DB will not be created and the judge won't show up in the judge table!
![image](https://user-images.githubusercontent.com/1689183/51651008-368b2480-1f3f-11e9-9d9b-8fdb8de3249f.png)

## View judges
You can view judges on the judge table. You can also edit their verticals here. If a judge is assigned to a vertical(s), they will get hacks from that vertical to review.
![image](https://user-images.githubusercontent.com/1689183/51651115-91bd1700-1f3f-11e9-8f8f-a93a8e55ed34.png)

## Setup before tournament
Make sure you input which vertical maps to which grand prize over here: 
https://github.com/TreeHacks/application-portal/blob/62c3b8413523046ea5fa9ef20c5179242215bc71/src/constants.ts#L39

```js
export const VERTICALS_TO_CATEGORIES = {
  "health": "Health Grand Prize",
  "safety": "Security Grand Prize",
  "awareness": "Energy Grand Prize",
  // Required for unit tests:
  "test1": "test1",
  "test2": "test2",
  "test3": "test3"
}
```

## Export
You can click "export as JSON" and the judges will export, ready to be fed into the judging Python scripts! Format is an array of items like this:
```json
[
    {
        "_id": 2,
        "categories": [
            "1"
        ],
        "title": "title1",
        "devpostUrl": "https://google.com",
        "reviews": [
            {
                "reader": {
                    "id": "abcdef-asdajsd-sadas-j76e2dd9",
                    "email": "judge@treehacks.com"
                },
                "creativity": 1,
                "technicalComplexity": 1,
                "socialImpact": 3,
                "comments": "asdasdad"
            }
        ],
        "__v": 1
    },
]
```

# Judges
## Login
Login at https://root.treehacks.com

## Review
Judges can review. They can also skip a hack if they don't want to review it. Once a hack has 3 reviews, it's no longer displayed in the queue or "number remaining".
![image](https://user-images.githubusercontent.com/1689183/51651465-d4cbba00-1f40-11e9-9114-4d91e7e344b4.png)

## TODO
* **TODO**: show stats such as # of applications reviewed on the judges table.
* **TODO**: show stats such as average ranking on the hacks table.
* **TODO**: allow judges to enter a custom table number on the judge review table.