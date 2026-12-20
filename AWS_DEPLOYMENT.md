# Week 8 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-api-1.0.0.jar` to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Nirdesh Neupane
- **Student ID:** 77576131
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://rest-calc-nirdesh-env.eba-ff2pd2fk.ap-southeast-2.elasticbeanstalk.com
- **POST `/api/calculate` Tested:** Yes — HTTP `201 Created`: `{"operation":"power","a":3.0,"b":2.0,"result":9.0,"timestamp":"2026-12-20T03:22:07.902435265Z"}`
- **Cleanup Confirmed (EB Environment Terminated):** Yes (environment `rest-calc-nirdesh-env` terminated, application `rest-calc-nirdesh` deleted, and S3 JAR removed)

## Reflection & Observations
1. `GET /api/{operation}` is a read-only, idempotent query that computes and returns the result from query parameters (`a`, `b`) without mutating server state—calling it repeatedly produces the same result and leaves history unchanged. `POST /api/calculate` accepts a JSON request body (`CalculationRequest`), computes the result, **mutates server state** by appending the timestamped `CalculationResponse` to the in-memory `history` list, and returns `201 Created`.
2. Output of `java -cp calculator-client/src RestApiClient` calling `http://rest-calc-nirdesh-env.eba-ff2pd2fk.ap-southeast-2.elasticbeanstalk.com` with `power`, `3`, `2`:
   ```text
   POST /api/calculate [201] -> {"operation":"power","a":3.0,"b":2.0,"result":9.0,"timestamp":"2026-12-20T03:22:07.902435265Z"}
   GET  /api/history   [200] -> [{"operation":"power","a":3.0,"b":2.0,"result":9.0,"timestamp":"2026-12-20T03:22:07.902435265Z"}]
   ```
   Additionally, `GET /` returned `HTTP 200 {"status":"ok","service":"ccd-week8-calculator-api"}`, `GET /api/power?a=2&b=5` returned `HTTP 200` (`result: 32.0`), `GET /api/divide?a=10&b=0` returned `HTTP 400 {"error":"Cannot divide by zero"}`, and `DELETE /api/history` returned `HTTP 200 {"cleared":true}`.
3. HTTP status codes provide clear, standardized contract semantics: `200 OK` confirms a successful query or action (e.g., `GET /api/{operation}`, `GET /api/history`, `DELETE /api/history`); `201 Created` signals that a `POST /api/calculate` request successfully created and recorded a new history entry; and `400 Bad Request` indicates a client input error (such as division by zero or an unknown operation) along with a structured JSON `error` message rather than a `500` server crash.
4. Because the Windows host had Java 17 and no local Maven, tests and packaging (`mvn -o -B -f calculator-api/pom.xml package`) ran inside the course Docker container (`alkimi/ccd-course:week1`, OpenJDK 21 + Maven 3.8.7) reusing the cached host `.m2` repository. Elastic Beanstalk detected `calculator-api-1.0.0.jar`, auto-generated a `Procfile`, and reached `Status: Ready` / `Health: Green (Ok)` in roughly 2 minutes.
5. After testing, I ran `aws elasticbeanstalk terminate-environment`, waited with `aws elasticbeanstalk wait environment-terminated`, ran `aws elasticbeanstalk delete-application`, removed `s3://elasticbeanstalk-ap-southeast-2-699933109195/rest-calc-nirdesh/calculator-api-1.0.0.jar` via `aws s3 rm`, and confirmed `aws elasticbeanstalk describe-applications --region ap-southeast-2` returned `{"Applications": []}`.
