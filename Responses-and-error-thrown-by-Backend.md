
| Status code | Meaning               | Triggering events                                                          |
|-------------|-----------------------|----------------------------------------------------------------------------|
| 200         | Ok                    | Action has been successfully executed                                      |
| 400         | Bad Request           | When a business logic error happened or path doesn't exist                 |
| 403         | Forbidden             | User doesn't have the role to use this route on this resource              |
| 404         | Not Found             | When a resource trying to be accessed is not found or doesn't exist        |
| 422         | Unprocessable Entity  | When an error occured with user's input because input is not correct       |
| 500         | Internal Server Error | When an error that server can't handle happened during an action execution |