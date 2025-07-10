We used Bruno as an open source alternative to Postman. Download the latest version of [Bruno](https://www.usebruno.com/downloads) for your operating system.

Start Bruno and click on `open collection`. Navigate to the downloaded repo and open `/openapi/mietmiez-api-coverage`. It should look like that:
 
<img width="1112" height="1167" alt="Screenshot 2025-07-10 at 18 54 49" src="https://github.com/user-attachments/assets/9b9ff768-ae96-400a-b760-da32ea43af7b" />

On the left side is an overview over all supported REST-endpoints with short title and description. To test them automatically, click on the three dots besides a folder like `user` and click on `Run`.

> Warning: Some requests **have to fail** (which means that a code != 2XX is returned) in order to test edge cases. Some tests have names like `Delete user (failure: unauthenticated)`.

Here's an example of how user registration (POST `/user`) looks like:

<img width="1112" height="1167" alt="Screenshot 2025-07-10 at 18 57 10" src="https://github.com/user-attachments/assets/2216b6b2-9398-4b08-97ca-97f0fa286a69" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ba5f0eea-4c52-487e-9ad0-4dc093624d20" />


> ⚠️ The tests are not exhaustive and don't contain checks for every single query and all expected responses for that query!

> ⚠️ Depending on your local setup running all test might fail because some parameters like activation tokens or password reset tokens for users have to be put in manually before running the query! As mentioned this depends on your environments settings in `configs/.backend.env`.

> ⚠️ Notice that you need a running installation of MietMiez with no data inserted previously (to achieve that, just delete the `data` folder)