Rating entity is provides a way for the users to rate FAQs by upvoting or downvoting content. Registered users can rate content while non-registered users can only view the content. Attributes are as ff;

| Rate_id | int, index, not null |
|---------|----------------------|
| Value   | text                 |
| Ques_id | int, not null        |
| User_id | int, not null        |