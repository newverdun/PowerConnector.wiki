## Bienvenido a la documentación de PowerConnector!


### Primeros pasos:

Lo primero es saber los tipos de proveedor que soporta el conector, actualmente se tiene soporte para MySQL, SqlServer y SQLite.
```csharp
ProviderType.MySQL
ProviderType.SqlServer
ProviderType.SQLite
```

En cuanto a la cadena de conexión debe ser adecuada a cada fuente de datos, el pagina de [ConnectionStrings] (https://www.connectionstrings.com/) puede encontrar un sin número de ejemplos de conexiones a diferentes fuentes de datos.

**¿Cómo se inicializa PowerConnector?**

Esta librería cuenta con una interface y una clase para su inicialización, también es importante llamar al método Dispose para liberar los recursos utilizados y lo más importante cerrar la conexión a la fuentes de datos. A continuación se muestra un ejemplo.
```csharp
// Forma #1
IPowerConnector powerConnector = new PowerConnector(ProviderType.MySQL, "connectionString...");
// Operaciones...
powerConnector.Dispose();

// Forma #2
using(IPowerConnector powerConnector = new PowerConnector(ProviderType.MySQL, "connectionString..."))
{
   // Operaciones...
}

```