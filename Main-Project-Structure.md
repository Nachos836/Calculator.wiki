There are two major folders: `Architecture` and `ThirdParty` (if something is unity-related or unsafe to move — leave it at the root)

`Architecture` represents `Clear Architecture` by `folders`|`assemblies`:
1. Domain — Value Objects, Aggregates and Entities
2. Application — Bussiness rules declarations and business logic implementation
3. Infrastructure — Implementation of business rules which required persistence and state management in DB, contains related part of DI
4. Presentation — UI and Unity Engine-related logic to make use of the Application layer, also contains Entry Point and Major DI with Root Scope

Architecture strictly followed modern .net Clear Architecture
![clean_arch](https://github.com/Nachos836/Calculator/assets/41029794/b77294f4-a554-4873-88dc-619964b243e2)

`ThirdParty` contains features without any architecture-related dependency (they could be dependent only on each other).
Ideally, they should not have UnityEngine dependencies (this one rather be placed inside the Presentation layer)
1. `BypassUnityLimitations` — module which contains missed `.net` related code to make certain features in unity work (`init`-only setters and `record struct`, for example)
2. `Roslyn` — this project contains source generators and analyzers to use in the whole project (protects from stupid errors)
3. `Functional` — Railway Oriented Programming. Result-patter, monads and descriminated unios. Essential module for writing logic and avoiding using exceptions as flow control utility