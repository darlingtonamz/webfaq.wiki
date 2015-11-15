Comments entity is a vital part of this application as user feedback is greatly valued, most importantly so they can be incorporate to make the content better. 

| Comment_id | int, index, not null |
|------------|----------------------|
| Content    | text                 |
| Ques_id    | int, not null        |
| User_id    | int, not null        |

Comments created by users are recorded and indexed with an id both comment and user based. Here, a non-member does not have the privilege to comment on a FAQ. 