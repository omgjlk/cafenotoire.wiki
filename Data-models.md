### Review
The basic heart of this app is a review of a coffee.

| coffee_id  | grind | serving_id | rating | notes | reviewer_id |
| --- | --- | --- | --- | --- | --- |
| int | string | int | float | string | int |

* A review belongs to a reviewer.
* A review belongs to a coffee.
* A review belongs to a serving.


***


### Coffee
You can't review without the brew.

| id | roaster_id | name |
| --- | --- | --- |
| int | int | string |

* A coffee has many reviewers.
* A coffee has many servings.
* A coffee belongs to a roaster.


***


### Roaster
They take the beans and make the magic happen.

| id | name | location |
| --- | --- | --- |
| int | string | string |

* A roaster has many coffees.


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