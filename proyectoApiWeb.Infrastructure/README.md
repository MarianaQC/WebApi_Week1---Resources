# CAMINO A ARQUITECTURA DDD - ARQUITECTURA EN CAPAS

#### DOMAIN:
Cerebro de la app - pasa los datos (No se toca, es independiente) Modelos -Interfaces

---
#### API:
Las API (Interfaces de Programación de Aplicaciones) permiten que diferentes
sistemas de software se comuniquen entre sí.
---
#### APLICATION:
Es la capa que usa las reglas del dominio para cumplir los casos de uso (CRUD, registro, login)

“Casos de uso” o servicios que coordinan la lógica del dominio.

No sabe cómo se guardan los datos (solo llama a interfaces).

Se comunica con la capa Infrastructure por medio de interfaces del dominio.

---
#### INFRAESTRUCTURE:
Es la capa que implementa cómo se hacen las cosas:
cómo se guarda, cómo se conecta, cómo se envían datos
(Conexión a base de datos, archivos, APIs externas, correo, logs)


Customer.API - Customer.Application - Customer.Domain - Customer Infraestructure.


```
┌------------------------------┐
│  Presentation (WebAPI)       │  ← Controllers
├------------------------------┤
│  Application (Services)      │  ← CustomerService
├------------------------------┤
│  Domain (Entities)           │  ← Customer
├------------------------------┤
│  Infra – Repositorio en Mem. │  ← CustomerInMemoryRepo
└------------------------------┘
```
--- 
#### COMO CREAR NUESTRA PROPIA API - ARQUITECTURA


```bash
  dotnet new sln -n projectname
```


```bash
  dotnet new webapi -n projetname.Api
```

```bash
  dotnet new classlib -n projectname.Application
```

```bash
  dotnet new classlib -n projectname.Domain
```

```bash
  dotnet new classlib -n projectname.Infrastructure
```

--- 

### Agragamos los proyectos a la solucion

* Este comando simplemente registra los proyectos dentro de la solución para que Raider los reconozca como parte del mismo conjunto.

```bash
  dotnet sln add projectname.Api projectname.Application projectname.Domain projectname.Infrastructure
```

---

### Crear referencias entre los proyectos

Después de agregarlos, tenemos que decirle a cada uno quién depende de quién,
para que pueda usar su código.

    (Esto se hace con dotnet add <proyecto> reference <otroProyecto>.)


* Le dice al proyecto API que depende del proyecto Application
```bash
  dotnet add apiWeb.Api reference apiWeb.Application 
```

* Le dice al proyecto Application que puede usar las clases e interfaces del Domain.
```bash
  dotnet add apiWeb.Application reference apiWeb.Domain 
```

* Aquí le dices al proyecto Application que también puede usar el código de Infrastructure.
```bash
  dotnet add apiWeb.Infrastructure reference apiWeb.Application
```

* Con esto, el proyecto Infrastructure puede usar clases o configuraciones de la Application.
```bash
  rider .
```

RECUERDA: Borrar todas las clase1 que contiene el proyecto al momento de crearlo.

---
![EstrucGeneralArq.png](IMG/EstrucGeneralArq.png)

---


🔧 ¿Qué es la inyección de dependencias (DI)?

Es un patrón de diseño que permite “inyectar” (entregar) las dependencias que una clase necesita en lugar de que la clase las cree directamente.
La inyección de dependencias es un patrón de diseño que permite que los objetos no creen sus propias dependencias, sino que se les proporcionen desde fuera (por ejemplo, desde el sistema de DI de .NET). Esto hace que el código sea:

Más fácil de probar (puedes inyectar "mocks" en lugar de servicios reales).
Más flexible y mantenible.

---
### 🧩  INYECCIÓN DE DEPENDENCIAS (DI)

**Definición**  
Es un patrón de diseño que permite “inyectar” (entregar) las dependencias que una clase necesita en lugar de que la clase las cree directamente.  
Beneficios: desacoplamiento, testabilidad, mantenibilidad, cumplimiento SOLID (principalmente DIP).

**Tipos de inyección en C# (ejemplos con `Microsoft.Extensions.DependencyInjection`)**

| Tipo | Cómo se ve | Cuándo usarlo |
|---|---|---|
| **Constructor** | `public Servicio(IDep dep)` | ❗Recomendado 99 % del tiempo. La dependencia es obligatoria y no cambia durante la vida del objeto. |
| **Propiedad (setter)** | `[FromServices] public IDep Dep { get; set; }` | Solo cuando la dependencia es opcional o puede cambiar en runtime (raro). |
| **Método** | `public void Accion(IDep dep)` | Solo cuando la dependencia varía por llamada (por ejemplo, estrategias dentro de un bucle). |
| **Service Locator** | `var d = provider.GetService<IDep>()` | ❌ Anti-patrón; solo en legacy o cuando no hay otra opción. |

---

### 🧠 Tipos de dependencias C#

En .NET existen **3 tipos principales de dependencias** que se pueden inyectar dependiendo del tiempo de vida (lifetime) del objeto:

| Tipo de dependencia | Descripción                                               | Cuándo se usa                                                                                                        | Ejemplo de registro                                           |
| ------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Transient**       | Se crea una nueva instancia **cada vez que se solicita**. | Cuando el servicio **no guarda estado**, es decir, no necesita mantener datos entre solicitudes.                     | `services.AddTransient<ICustomerService, CustomerService>();` |
| **Scoped**          | Se crea **una sola instancia por cada solicitud HTTP**.   | En aplicaciones web, cuando los datos deben ser **coherentes dentro de la misma petición**, pero distintos en otras. | `services.AddScoped<ICustomerService, CustomerService>();`    |
| **Singleton**       | Se crea **una sola instancia para toda la aplicación**.   | Cuando el servicio **debe compartirse** y mantener estado global, por ejemplo, configuraciones o caché.              | `services.AddSingleton<ILogger, Logger>();`                   |


### 🧭 ¿Cuándo usar cada una y por qué?




#### 1️⃣ Transient

🔹 Se usa cuando no necesitas guardar datos entre llamadas.

🔹 Es liviana y flexible.

🔹 Ideal para servicios simples o operaciones breves.

Ejemplo: un servicio que solo valida correos o convierte formatos.

services.AddTransient<IEmailValidator, EmailValidator>();

---

#### 2️⃣ Scoped

🔹 Se usa cuando una instancia debe mantenerse igual dentro de una misma solicitud, pero no entre usuarios distintos.

🔹 Muy común en aplicaciones web (ASP.NET) con controladores y repositorios.

Ejemplo: un servicio que maneja clientes por cada petición HTTP.

services.AddScoped<ICustomerService, CustomerService>();

---

#### 3️⃣ Singleton

🔹 Se usa cuando solo debe existir una única instancia global.

🔹 Ideal para servicios de configuración, logging, conexiones globales, etc.

⚠️ No usarlo para repositorios o servicios que cambian datos dinámicos, porque puede causar conflictos.

Ejemplo:

services.AddSingleton<IAppSettings, AppSettings>();

--- 

#### 📘 Resumen

| Tipo        | Crea instancia      | Ideal para                      | Ejemplo                       |
| ----------- | ------------------- | ------------------------------- | ----------------------------- |
| `Transient` | Cada vez que se usa | Servicios livianos, sin estado  | Validadores, helpers          |
| `Scoped`    | Una por petición    | Lógica de negocio, repositorios | CustomerService, Repositories |
| `Singleton` | Una por app         | Configuración, logs, caché      | Logger, Configuración global  |

