[README.md](https://github.com/user-attachments/files/22462111/README.md)
# RGPV Spring Boot Webhook Solver (skeleton)

This repository contains a Spring Boot application skeleton that implements the required flow:

1. On application startup (no controller needed), it sends a POST to:
   `https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA`
   with JSON body `{ "name", "regNo", "email" }`.

2. It expects a JSON response containing a `webhook` URL and an `accessToken`.

3. Based on the last two digits of `regNo` (configured in `application.properties`), it picks either Question 1 or Question 2. The links are already set to the Google Drive links included in the assignment.

4. It attempts to fetch the question text from the selected link (works if the link serves raw text). If fetching fails, place your final SQL query into `app.finalQuery` in `src/main/resources/application.properties`.

5. It sends the final SQL query to the returned webhook using the `accessToken` in the `Authorization` header.

## How to use

- Edit `src/main/resources/application.properties`:
  - Set `app.name`, `app.regNo`, `app.email`.
  - If you already solved the SQL, set `app.finalQuery=SELECT ...;`

- Build:
```bash
mvn clean package
```
- Run:
```bash
java -jar target/rgpv-webhook-0.0.1-SNAPSHOT.jar
```

The program will log whether it could fetch the question and whether posting the final query succeeded.

## Notes / Limitations

- The project skeleton uses `RestTemplate` so it follows the assignment requirement.
- Because the Google Drive links in the assignment often serve an HTML page (not raw text), automatic fetching/parsing of the actual question PDF is non-trivial. If you want the app to parse a PDF automatically, include a publicly accessible raw PDF URL or place the PDF inside the project and implement PDF parsing (e.g., Apache PDFBox).
- The code posts `Authorization: Bearer <accessToken>`. If the API expects the raw token without `Bearer ` prefix, update `WebhookService.postFinalQuery()` accordingly.

## What I produced for you

- This project skeleton (source + README).
- A zip file ready to upload to GitHub.

If you'd like, provide the actual question PDF(s) or paste the SQL question text and I will:
- produce the exact step-by-step SQL solution, and
- update `app.finalQuery` with the final SQL and regenerate the zip including the SQL answer.
