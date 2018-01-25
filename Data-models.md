### Review
The basic heart of this app is a review of a coffee.

| roast_id  | grind | serving_id | rating | notes | reviewer_id |
| --- | --- | --- | --- | --- | --- |
| int | string | int | float | text | int |

* A review belongs to a reviewer.
* A review belongs to a roast.
* A review belongs to a serving.


***


### Roast
You can't review without the brew. We name it Roast because "Coffee" is a reserved name in Rails...

| id | roaster_id | name |
| --- | --- | --- |
| int | int | string |

* A roast has many reviewers.
* A roast has many servings.
* A roast belongs to a roaster.


***


### Roaster
They take the beans and make the magic happen.

| id | name | location |
| --- | --- | --- |
| int | string | string |

* A roaster has many roasts.


***


### Reviewer
Yeah, well, you know, that's just, like, your opinion, man.

| id | name | location |
| --- | --- | --- |
| int | string | string |

* A reviewer has many reviews.


***


### Serving
Open face, insert coffee.

| id | name |
| --- | --- |
| int | string |

* A serving has many reviews.