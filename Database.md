## EA

![ea](https://user-images.githubusercontent.com/61196626/181190848-25f7c3d0-095b-4b6b-8a26-503c27fe3348.png)

## MLD

![mld](https://user-images.githubusercontent.com/61196626/181197249-cf1f0377-c2bf-4e8d-96a9-f123f563a914.png)

# BD Fields types and sizes

| Table        | Field                  | Type                | Size         | Source                                                                                                  |
|--------------|------------------------|---------------------|--------------|---------------------------------------------------------------------------------------------------------|
| all          | id                     | id (bigIncrements)  |              | aucune                                                                                                  |
| all          | switch uuid            | string              | 254 chars    | https://stackoverflow.com/questions/386294/what-is-the-maximum-length-of-a-valid-email-address          |
| user         | name                   | string              | 50 chars     | https://stackoverflow.com/questions/20958/list-of-standard-lengths-for-database-fields                  |
| user         | surname                | string              | 50 chars     | https://stackoverflow.com/questions/20958/list-of-standard-lengths-for-database-fields                  |
| user         | email                  | string              | 254 chars    | https://stackoverflow.com/questions/386294/what-is-the-maximum-length-of-a-valid-email-address          |
| user         | password               | string              | 64 chars     |                                                                                                         |
| user         | require status email   | boolean             | 1 Bytes      |                                                                                                         |
| user         | require files email    | boolean             | 1 Bytes      |                                                                                                         |
| user         | require messages email | boolean             | 1 Bytes      |                                                                                                         |
| user         | last email sent        | timestamp           | 4 Bytes      |                                                                                                         |
| device       | name                   | string              | 50 chars     |                                                                                                         |
| device       | description            | text                | 65'535 chars |                                                                                                         |
| file type    | name                   | string              | 10 chars     | https://stackoverflow.com/questions/417103/max-file-extension-length                                    |
| file type    | mime type              | string              | 255 chars    | https://stackoverflow.com/questions/643690/maximum-mimetype-length-when-storing-type-in-db              |
| role         | name                   | string              | 12 chars     |                                                                                                         |
| job category | acronym                | string              | 3 chars      |                                                                                                         |
| job category | name                   | string              | 50 chars     |                                                                                                         |
| job          | title                  | string              | 50 chars     |                                                                                                         |
| job          | description            | text                | 65'535 chars |                                                                                                         |
| job          | deadline               | date                | 3 Bytes      |                                                                                                         |
| job          | rating                 | unsignedTinyInteger | 1 Bytes      |                                                                                                         |
| job          | working_hours          | float               | 4 (3,1)      |                                                                                                         |
| job          | status                 | enum                |              |                                                                                                         |
| event        | type                   | enum                |              |                                                                                                         |
| event        | to notify              | boolean             | 1 Bytes      |                                                                                                         |
| event        | data                   | string              | 255 chars     |                                                                                                         |
| file         | name                   | string              | 255 chars    | https://stackoverflow.com/questions/265769/maximum-filename-length-in-ntfs-windows-xp-and-windows-vista |
| file         | hash                   | string              | 64 chars     | https://stackoverflow.com/questions/2240973/how-long-is-the-sha256-hash                                 |
| file         | directory              | string              | 2 chars      |                                                                                                         |
| message      | text                   | text                | 65'535 chars |                                                                                                         |

