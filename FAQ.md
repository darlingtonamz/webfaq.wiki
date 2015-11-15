FAQ entity is representation of the FAQs in the application database. It exhibit attributes below in a tabular form;

| FAQ_id  | int, index, not null |
|---------|----------------------|
| Title   | text                 |
| User_id | int, not null        |

* FAQ_id is uniquely generated to each content created by the user to tightly couple them. Every content generate is assigned an id which ties it to the QuesAns entity so retrieval of data will be easy.
* Title is an attribute dedicated to the type of FAQ the user is creating so the user can group the content under either general or specific context.
* User_id is to associate the User entity to the FAQ entity. Every user creating content in the system is tied the FAQs created by that user. 