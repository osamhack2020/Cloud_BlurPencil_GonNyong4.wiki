## user (유저 정보)
| name           | description                    | type     | required | unique | default  |
|----------------|--------------------------------|----------|----------|--------|----------|
| user_id        | user's ID                      | String   | true     | true   |          |
| user_email     | user's email                   | String   | true     | true   |          |
| user_pw        | user's password(TODO: encrypt) | String   | true     |        |          |
| user_log       | user's work log                | [String] |          |        | []       |
| user_createdAt | day of account created         | Date     |          |        | Date.now |
| user_updateAt  | last day of loged-in           | Date     |          |        | Date.now |

## work (작업 정보)
| name     | description        | type     | required | unique | default  | ref    |
|----------|--------------------|----------|----------|--------|----------|--------|
| user_oid | user's object ID   | ObjectId | true     |        |          | 'User' |
| fileName | worked file's name | String   | true     |        | ''       |        |
| workedAt | working date       | Date     |          |        | Date.now |        |