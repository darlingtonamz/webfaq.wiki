QuesAns entity is represents the questions and answers the users create. Associative attributes are 

| QuesAns_id | int, index |
|------------|----------------|
| Questions  | text           |
| Answers    | text           |
| FAQ_id     | int, not null  |

QuesAns_id uniquely identifies the questions and answers created by a user with a 1-N relationship of a type int with indexes.
Questions is of type text with questions as content.
Answers is no different from questions.
FAQ_id is a foreign index from the FAQ entity providing link between User entity and the QuesAns entity and is of type int.
