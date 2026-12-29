^learnkit-119869426
T | C# y ASP.NET |
MCQ | ¿Cuánto vive un servicio scoped? |
A | Una instancia por petición |
O | Una instancia por aplicación |
O | Una instancia cada vez que se resuelve |
O | Una instancia por sesión de usuario |

^learnkit-320014916
T | C# y ASP.NET |
MCQ | ¿Por qué un singleton no debe depender de un servicio scoped? |
A | Porque retendría esa instancia durante toda la vida de la aplicación (captive dependency) |
O | Porque el contenedor no puede crear singletons con parámetros |
O | Porque el servicio scoped pasaría a ser transient |
O | Porque cada petición crearía un singleton nuevo |

^learnkit-602446764
T | C# y ASP.NET |
MCQ | ¿Por qué importa el orden del middleware? |
A | Cada componente envuelve al siguiente, así que el primero puede cambiar o cortar lo que viene después |
O | El middleware se ejecuta por orden alfabético si no se registra |
O | Solo el último middleware registrado recibe la petición |
O | El orden solo afecta al tiempo de arranque |

^learnkit-926620862
T | C# y ASP.NET |
MCQ | ¿Qué aporta `async`/`await` a un servidor web? |
A | El hilo queda libre mientras espera la E/S y puede atender otras peticiones |
O | Cada petición usa la CPU más rápido |
O | Cada await crea un hilo dedicado nuevo |
O | Las consultas a la base de datos se ejecutan en paralelo solas |

^learnkit-218087803
T | C# y ASP.NET |
MCQ | ¿Por qué evitar `.Result` y `.Wait()`? |
A | Porque bloquean el hilo y pueden provocar un interbloqueo (deadlock) |
O | Porque descartan las excepciones de la tarea |
O | Porque solo funcionan dentro de métodos async |
O | Porque arrancan la tarea por segunda vez |

^learnkit-637181280
T | C# y ASP.NET |
MCQ | ¿Dónde se ejecuta un filtro sobre un `IQueryable`? |
A | En la base de datos, traducido a SQL |
O | En memoria, después de cargar todas las filas |
O | En el navegador |
O | La primera fila en la base de datos y el resto en memoria |

^learnkit-139398930
T | C# y ASP.NET |
MCQ | ¿Qué es el problema N+1 de consultas? |
A | Una consulta para la lista y otra más por cada fila |
O | Una consulta que devuelve una fila de más |
O | Repetir la misma consulta en cada sesión de usuario |
O | Unir N tablas en una sola consulta |

^learnkit-462729478
T | C# y ASP.NET |
MCQ | ¿Cuándo usas `AsNoTracking()`? |
A | En lecturas que no se van a guardar: menos memoria y más rapidez |
O | Antes de actualizar entidades, para guardar solo los cambios |
O | Para desactivar el log de SQL |
O | Para que otras transacciones no puedan leer las filas |

^learnkit-668375739
T | C# y ASP.NET |
MCQ | ¿Qué significa el estado 403? |
A | Autenticado, pero sin permiso |
O | Sin autenticar |
O | El recurso no existe |
O | El cuerpo de la petición no es válido |

^learnkit-867436922
T | C# y ASP.NET |
MCQ | ¿Qué métodos HTTP son idempotentes? |
A | GET |
A | PUT |
A | DELETE |
O | POST |
O | PATCH (siempre) |

^learnkit-892203113
T | C# y ASP.NET |
MCQ | ¿Por qué devolver DTOs en lugar de entidades? |
A | Para evitar el over-posting y la fuga de columnas, y mantener estable la API |
O | Porque las entidades no se pueden serializar a JSON |
O | Para que las consultas sean transaccionales |
O | Para que el cliente pueda cambiar el esquema |

^learnkit-482304882
T | C# y ASP.NET |
Q | ¿Cuánto vive un servicio scoped? |
A | Una instancia por petición |

^learnkit-655748281
T | C# y ASP.NET |
Q | ¿Por qué un singleton no debe depender de un servicio scoped? |
A | Porque retendría esa instancia durante toda la vida de la aplicación (captive dependency) |

^learnkit-773809347
T | C# y ASP.NET |
Q | ¿Por qué importa el orden del middleware? |
A | Cada componente envuelve al siguiente, así que el primero puede cambiar o cortar lo que viene después |

^learnkit-366290127
T | C# y ASP.NET |
Q | ¿Qué aporta `async`/`await` a un servidor web? |
A | El hilo queda libre mientras espera la E/S y puede atender otras peticiones |

^learnkit-770119987
T | C# y ASP.NET |
Q | ¿Por qué evitar `.Result` y `.Wait()`? |
A | Porque bloquean el hilo y pueden provocar un interbloqueo (deadlock) |

^learnkit-817234298
T | C# y ASP.NET |
Q | ¿Dónde se ejecuta un filtro sobre un `IQueryable`? |
A | En la base de datos, traducido a SQL |

^learnkit-386644867
T | C# y ASP.NET |
Q | ¿Qué es el problema N+1 de consultas? |
A | Una consulta para la lista y otra más por cada fila |

^learnkit-495405965
T | C# y ASP.NET |
Q | ¿Cuándo usas `AsNoTracking()`? |
A | En lecturas que no se van a guardar: menos memoria y más rapidez |

^learnkit-913623940
T | C# y ASP.NET |
Q | ¿Qué significa el estado 403? |
A | Autenticado, pero sin permiso |

^learnkit-363353378
T | C# y ASP.NET |
Q | ¿Qué métodos HTTP son idempotentes? |
A | GET, PUT y DELETE; también HEAD y OPTIONS |

^learnkit-420821523
T | C# y ASP.NET |
Q | ¿Por qué devolver DTOs en lugar de entidades? |
A | Para evitar el over-posting y la fuga de columnas, y mantener estable la API |
