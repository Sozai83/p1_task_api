# Things I learned with this project
## What is Zod and why is it useful?
Zod allows the application to validate the code at runtime. I first thought it might not be nessesary as Typescript does it at complile.
I learned that checkes at runtime is useful for trusted boundaries where the application receives any data from external services.
For this application, since it accepts user input for APIs, it is good to have Zod (or some sort of runtime input checks).

**Useful guideline
| Data source                          | TypeScript alone | Add Zod    |
| ------------------------------------ | ---------------- | ---------- |
| Internal function arguments          | Usually enough   | Usually no |
| Object literals created in your code | Usually enough   | Usually no |
| HTTP request body                    | Not enough       | Yes        |
| User input                           | Not enough       | Yes        |
| fetch() response                     | Not enough       | Yes        |
| Environment variables                | Not enough       | Yes        |
| Trusted internal database layer      | Often enough     | Optional   |
| Third-party webhook                  | Not enough       | Yes        |