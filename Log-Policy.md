## Laravel official doc
We use the following log level available: \
https://laravel.com/docs/9.x/logging#log-levels

## Policy

| Log level | Trigger events                                                    |
|-----------|-------------------------------------------------------------------|
| Emergency | Not used yet                                                      |
| Alert     | Not used yet                                                      |
| Critical  | Not used yet                                                      |
| Error     | Error in server                                                   |
| Warning   | When a user doesn't have right to access a route and try to do it |
| Notice    | Not used yet                                                      |
| Info      | When a user access a route that he has rights to do it            |
| Info      | When an action from any Controller is successfull                 |
| Info      | When a business logic error happened                              |
| Info      | When there is a problem with file uploaded                        |
| Debug     | For any debug purpose                                             |

### Production minimum level
Only log from Warning and higher are written in production mode.