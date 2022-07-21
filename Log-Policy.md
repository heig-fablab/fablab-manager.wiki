## Laravel official doc
We use the following log level available: \
https://laravel.com/docs/9.x/logging#log-levels

## Policy

| Log level | Trigger events                               |
|-----------|----------------------------------------------|
| Emergency |                                              |
| Alert     |                                              |
| Critical  |                                              |
| Error     | Error in server                              |
| Warning   |                                              |
| Notice    |                                              |
| Info      |                                              |
| Debug     | For any debug purpose                        |

### Production minimum level
Only log from Warning and higher are written in production mode.