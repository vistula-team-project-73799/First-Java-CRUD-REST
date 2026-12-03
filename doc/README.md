# Screenshots

Taken while running the application locally (`./mvnw spring-boot:run`) and sending the requests in
[`requests.http`](requests.http).

| File | Shows |
|---|---|
| `01-app-running.png` | Application started in the terminal / IntelliJ |
| `02-gui.png` | Web GUI at http://localhost:8080/ |
| `03-get.png` | GET /api/tasks → 200 |
| `04-post.png` | POST /api/tasks → 201 Created |
| `05-put.png` | PUT /api/tasks/2 → 200 |
| `06-delete.png` | DELETE /api/tasks/4 → 204 No Content |
| `07-filter.png` | GET /api/tasks?title=readme → 200 |
| `08-error-404.png` | GET /api/tasks/9999 → 404 Not Found |
| `09-error-400.png` | POST with empty title → 400 Bad Request |
| `10-statistics.png` | GET /api/tasks/statistics → 200 |
| `11-tests.png` | `./mvnw test` → all tests passed |
