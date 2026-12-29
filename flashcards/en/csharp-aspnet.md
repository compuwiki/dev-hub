T | C# and ASP.NET |
MCQ | How long does a scoped service live? |
A | One instance per request |
O | One instance per application |
O | One instance per resolution |
O | One instance per user session |

T | C# and ASP.NET |
MCQ | Why must a singleton not depend on a scoped service? |
A | It would keep that instance for the whole life of the app (captive dependency) |
O | The container cannot create singletons with parameters |
O | The scoped service would become transient |
O | It makes every request create a new singleton |

T | C# and ASP.NET |
MCQ | Why is middleware order important? |
A | Each component wraps the next, so what runs first can change or stop what follows |
O | Middleware runs in alphabetical order unless registered |
O | Only the last registered middleware receives the request |
O | The order only affects startup time |

T | C# and ASP.NET |
MCQ | What does `async`/`await` give a web server? |
A | The thread is freed while waiting for I/O and can serve other requests |
O | Each request runs faster on the CPU |
O | Every await creates a new dedicated thread |
O | Database queries run in parallel automatically |

T | C# and ASP.NET |
MCQ | Why avoid `.Result` and `.Wait()`? |
A | They block the thread and can deadlock |
O | They discard the exceptions of the task |
O | They only work inside async methods |
O | They start the task a second time |

T | C# and ASP.NET |
MCQ | Where does a filter run on an `IQueryable`? |
A | In the database, translated to SQL |
O | In memory, after loading every row |
O | In the browser |
O | In the database for the first row and in memory for the rest |

T | C# and ASP.NET |
MCQ | What is the N+1 query problem? |
A | One query for a list plus one more per row |
O | A query that returns one row too many |
O | Running the same query once per user session |
O | Joining N tables in a single query |

T | C# and ASP.NET |
MCQ | When do you use `AsNoTracking()`? |
A | For reads that will not be saved back: less memory and faster |
O | Before updating entities, to save only changes |
O | To disable SQL logging |
O | To stop other transactions from reading the rows |

T | C# and ASP.NET |
MCQ | What does status 403 mean? |
A | Authenticated but not allowed |
O | Not authenticated |
O | The resource does not exist |
O | The request body is invalid |

T | C# and ASP.NET |
MCQ | Which HTTP methods are idempotent? |
A | GET |
A | PUT |
A | DELETE |
O | POST |
O | PATCH (guaranteed) |

T | C# and ASP.NET |
MCQ | Why return DTOs instead of entities? |
A | To avoid over-posting and leaked columns, and keep the API stable |
O | Because entities cannot be serialized to JSON |
O | To make the database queries transactional |
O | So the client can change the schema |
