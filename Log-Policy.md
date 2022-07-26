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
| Info      | Info 1; Info 2; Info 3; Info 4                                    |
| Debug     | For any debug purpose                                             |

* Info 1: When a user access a route that he has rights to do it
* Info 2: When an action from any Controller is successfull
* Info 3: When a business logic error happen
* Info 4:  When there is a problem with file uploaded

### Production minimum level
Only log from Warning and higher are written in production mode.