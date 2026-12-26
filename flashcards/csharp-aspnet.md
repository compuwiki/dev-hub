#flashcards/aspnet

Singleton, scoped and transient: how long does each live?::One per application, one per request, one per resolution.

Why must a singleton not depend on a scoped service?::It would keep that instance for the whole life of the app (captive dependency).

Why is middleware order important?::Each component wraps the next: what runs first can change or stop what follows. Authentication goes before authorization.

What does `async`/`await` give a web server?::The thread is freed while waiting for I/O, so it can serve other requests.

Why avoid `.Result` and `.Wait()`?::They block the thread and can deadlock.

`IQueryable` or `IEnumerable`: where does the filter run?::`IQueryable` is translated to SQL and runs in the database; `IEnumerable` runs in memory.

What is the N+1 query problem?::One query for a list and one more per row. Fix with a projection (`Select`) or `Include`.

When do you use `AsNoTracking()`?::For reads that will not be saved back: less memory and faster.

Status 401 or 403?::401: not authenticated. 403: authenticated but not allowed.

Which HTTP methods are idempotent?::GET, PUT, DELETE (and HEAD, OPTIONS). POST is not; PATCH is not guaranteed.

Why return DTOs instead of entities?::To avoid over-posting and leaking columns, and to keep the API stable if the model changes.
