# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

Smart Water Web (智慧水务) is an ASP.NET Web Forms application (.NET Framework 4.5.2) for GIS-based water infrastructure management. It uses ArcGIS JavaScript API 4.16 (bundled locally), jQuery EasyUI, Bootstrap, and DataTables on the frontend, with C# `.ashx` HTTP handlers on the backend connecting to an Oracle database via Robin.EntLib ORM.

### Architecture

- **Smart.Water.Web/** — ASP.NET Web project (frontend HTML/JS/CSS + backend `.ashx` handlers)
- **Smart.Water.Data/** — Data access layer (class library, models + data access classes)
- **packages/** — NuGet packages and vendored DLLs (Robin.EntLib, Newtonsoft.Json, etc.)
- Pre-compiled DLLs are checked into `Smart.Water.Web/bin/` including proprietary Robin.EntLib libraries

### Building on Linux (Mono)

This project targets .NET Framework 4.5.2. On Linux, use **Mono's `mcs` compiler** directly — `xbuild` fails due to `Microsoft.Net.Compilers.1.0.0` injecting `/debug:portable` which is incompatible.

Build commands:
```bash
# Data layer
mcs -target:library -debug:full \
  -r:Smart.Water.Web/bin/Robin.EntLib.Common.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Core.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Data.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Data.Extension.dll \
  -r:Smart.Water.Web/bin/Robin.Data.Base.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Data.PostgreSQL.dll \
  -r:Smart.Water.Web/bin/MongoDB.dll \
  -r:Smart.Water.Web/bin/MongoDB.Bson.dll \
  -r:Smart.Water.Web/bin/MongoDB.Driver.dll \
  -r:Smart.Water.Web/bin/MongoDB.Driver.Core.dll \
  -r:Smart.Water.Web/bin/MongoDB.Driver.GridFS.dll \
  -r:Smart.Water.Web/bin/MongoDB.GridFS.dll \
  -r:Smart.Water.Web/bin/MongoDB.Repository.dll \
  -r:Smart.Water.Web/bin/MongoRepository.Net40.dll \
  -r:Smart.Water.Web/bin/Mono.Security.dll \
  -r:Smart.Water.Web/bin/MySql.Data.dll \
  -r:Smart.Water.Web/bin/Npgsql.dll \
  -r:System.Data \
  -out:Smart.Water.Data/bin/Debug/Smart.Water.Data.dll \
  Smart.Water.Data/BasePostgreSQL.cs \
  Smart.Water.Data/DataAccess/well/*.cs \
  Smart.Water.Data/Model/FormatedList.cs \
  Smart.Water.Data/Model/well/*.cs \
  Smart.Water.Data/Properties/AssemblyInfo.cs

# Web project
mcs -target:library -debug:full \
  -r:Smart.Water.Web/bin/Robin.EntLib.Common.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Core.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Data.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Data.Extension.dll \
  -r:Smart.Water.Web/bin/Robin.Data.Base.dll \
  -r:Smart.Water.Web/bin/Robin.XlsIO.Base.dll \
  -r:Smart.Water.Web/bin/MongoDB.dll \
  -r:Smart.Water.Web/bin/MongoDB.Bson.dll \
  -r:Smart.Water.Web/bin/MongoDB.Driver.dll \
  -r:Smart.Water.Web/bin/MongoDB.Driver.Core.dll \
  -r:Smart.Water.Web/bin/MongoDB.Driver.GridFS.dll \
  -r:Smart.Water.Web/bin/MongoDB.GridFS.dll \
  -r:Smart.Water.Web/bin/MongoDB.Repository.dll \
  -r:Smart.Water.Web/bin/MongoRepository.Net40.dll \
  -r:Smart.Water.Web/bin/Mono.Security.dll \
  -r:Smart.Water.Web/bin/MySql.Data.dll \
  -r:Smart.Water.Web/bin/Npgsql.dll \
  -r:Smart.Water.Web/bin/Robin.EntLib.Data.PostgreSQL.dll \
  -r:packages/Newtonsoft.Json.dll \
  -r:packages/Microsoft.CodeDom.Providers.DotNetCompilerPlatform.1.0.0/lib/net45/Microsoft.CodeDom.Providers.DotNetCompilerPlatform.dll \
  -r:Smart.Water.Data/bin/Debug/Smart.Water.Data.dll \
  -r:System.Web -r:System.Data -r:System.Runtime.Serialization \
  -out:Smart.Water.Web/bin/Smart.Water.Web.dll \
  Smart.Water.Web/Handler/*.ashx.cs \
  Smart.Water.Web/Properties/AssemblyInfo.cs
```

After building, copy the Data DLL: `cp Smart.Water.Data/bin/Debug/Smart.Water.Data.dll Smart.Water.Web/bin/`

### Running the Dev Server

Use **nginx** (port 8080) + **fastcgi-mono-server4** (port 9000) to host the application:

```bash
# Start FastCGI Mono server (background)
fastcgi-mono-server4 /applications="/:/workspace/Smart.Water.Web/" /socket=tcp:127.0.0.1:9000 --printlog &

# Start nginx (config at /etc/nginx/sites-enabled/smart-water.conf)
sudo nginx
```

Access the application at: `http://localhost:8080/index.html`

### Key Gotchas

- **XSP4 is broken** on Mono 6.8 due to `Mono.Security.Protocol.Tls.PrivateKeySelectionCallback` removal. Use `fastcgi-mono-server4` + nginx instead.
- **xbuild fails** for the Web project because `Microsoft.Net.Compilers.1.0.0` injects `/debug:portable` which conflicts with Mono's CSC. Use `mcs` directly.
- The **Oracle database** is required for full backend functionality. Without it, the frontend loads but data operations (CRUD via `.ashx` handlers) return empty/error responses.
- **No automated tests** exist in this repository.
- The `Web.config` connection string uses `localhost/liu` as the Oracle Data Source — modify for your environment.
