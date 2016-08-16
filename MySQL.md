When you set up MySQL it is important that you use utf8mb4 for alllllll text fields. This problem arises because Tweets support a wide range of unicode and only utf8mb4 can support all of them (more than utf8). If you are running python and you get an error like

    mysql.connector.errors.DatabaseError: 1366 (HY000): Incorrect string value: '\xF0\x9F\x92\x94' for column 'ParentText' at row 1

That is probably because you don't have quite the right unicode settings.

