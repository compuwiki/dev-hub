# Programming Languages Index

A practical index of major programming languages, classified by type, common use, execution model, and best-fit scenarios.

## Column Guide

- Type: Compiled, interpreted, VM/JIT, transpiled, or mixed.
- Primary Use: Most common real-world use.
- Typical Domains: Where the language is heavily used.
- Paradigm: Main programming style(s).
- Best For: Strongest practical use case.

## 1) General-Purpose and Enterprise

| Language    | Type             | Primary Use                         | Typical Domains                                 | Paradigm               | Best For                               |
|-------------|------------------|-------------------------------------|-------------------------------------------------|------------------------|----------------------------------------|
| C           | Compiled         | Systems and embedded software       | OS, drivers, firmware, libraries                | Procedural             | Maximum control and portability        |
| C++         | Compiled         | High-performance software           | Game engines, finance, real-time systems        | Multi-paradigm         | Performance-critical applications      |
| Java        | VM/JIT           | Enterprise backends                 | Banking, large business systems, Android legacy | OOP, functional        | Large maintainable systems             |
| C#          | VM/JIT (CLR)     | Application and backend development | Web APIs, desktop apps, game dev (Unity)        | OOP, functional        | Full-stack .NET ecosystems             |
| Go          | Compiled         | Cloud-native backend services       | Microservices, infra tooling, DevOps            | Procedural, concurrent | Simple scalable network services       |
| Rust        | Compiled         | Safe systems programming            | Systems tools, backend, security, embedded      | Multi-paradigm         | Memory-safe high-performance systems   |
| Swift       | Compiled         | Apple platform development          | iOS, macOS, server Swift                        | OOP, protocol-oriented | Native Apple applications              |
| Kotlin      | VM/JIT (+native) | Modern JVM and Android development  | Android, backend, multiplatform                 | OOP, functional        | Safer Java-compatible development      |
| Scala       | VM/JIT           | Data and backend systems            | Data pipelines, distributed systems             | Functional, OOP        | Complex typed functional JVM workloads |
| Objective-C | Compiled         | Legacy Apple app development        | Older iOS/macOS codebases                       | OOP                    | Maintaining legacy Apple apps          |

## 2) Scripting, Automation, and Web

| Language   | Type               | Primary Use                     | Typical Domains                         | Paradigm                   | Best For                               |
|------------|--------------------|---------------------------------|-----------------------------------------|----------------------------|----------------------------------------|
| JavaScript | Interpreted/JIT    | Frontend and full-stack web     | Browser apps, Node.js services          | Multi-paradigm             | Interactive web applications           |
| TypeScript | Transpiled (to JS) | Scalable web app development    | Frontend frameworks, backend Node.js    | OOP, functional            | Large JS codebases with type safety    |
| Python     | Interpreted        | General scripting and data work | Automation, AI/ML, backend, scripting   | Multi-paradigm             | Rapid development and prototyping      |
| Ruby       | Interpreted        | Web and scripting               | Rails apps, automation tools            | OOP                        | Productive web MVPs                    |
| PHP        | Interpreted/JIT    | Server-side web development     | CMS, APIs, web platforms                | Procedural, OOP            | Fast web deployment and CMS ecosystems |
| Perl       | Interpreted        | Text and system scripting       | Legacy automation, parsing pipelines    | Procedural, scripting      | Fast text processing tasks             |
| Lua        | Interpreted        | Embeddable scripting            | Games, Nginx/OpenResty, plugins         | Procedural                 | Lightweight embedded scripting         |
| Bash       | Interpreted        | Shell automation                | CI/CD scripts, server automation        | Scripting                  | Unix task orchestration                |
| PowerShell | Interpreted        | System automation               | Windows admin, cloud automation, DevOps | Scripting, object pipeline | Microsoft ecosystem automation         |

## 3) Data, Scientific Computing, and Analytics

| Language     | Type            | Primary Use                           | Typical Domains                                 | Paradigm               | Best For                              |
|--------------|-----------------|---------------------------------------|-------------------------------------------------|------------------------|---------------------------------------|
| R            | Interpreted     | Statistical computing                 | Data science, academia, reporting               | Functional, vectorized | Advanced statistics and visualization |
| Julia        | JIT             | High-performance scientific computing | Numerical analysis, simulation, ML research     | Multi-paradigm         | Math-heavy workloads with speed       |
| MATLAB       | Interpreted/JIT | Numerical computing                   | Engineering, signal processing, control systems | Matrix-oriented        | Rapid technical prototyping           |
| SAS          | Interpreted     | Enterprise analytics                  | Healthcare, finance, regulatory analytics       | Procedural             | Regulated statistical workflows       |
| Stata        | Interpreted     | Econometrics and statistics           | Economics, policy, social science               | Procedural             | Econometric analysis                  |
| SQL (family) | Declarative     | Data querying and manipulation        | Relational databases, analytics                 | Declarative            | Structured data access                |

## 4) Functional and Logic-Oriented Languages

| Language    | Type                 | Primary Use                       | Typical Domains                            | Paradigm        | Best For                              |
|-------------|----------------------|-----------------------------------|--------------------------------------------|-----------------|---------------------------------------|
| Haskell     | Compiled             | Pure functional programming       | Compilers, research, financial tooling     | Functional      | Correctness-heavy functional systems  |
| Elixir      | VM (BEAM)            | Fault-tolerant distributed apps   | Messaging, realtime systems, web backends  | Functional      | Highly concurrent resilient services  |
| Erlang      | VM (BEAM)            | Telecom-grade concurrency         | Distributed systems, messaging             | Functional      | Soft real-time distributed systems    |
| F#          | VM/JIT               | Functional-first .NET development | Data processing, finance, services         | Functional, OOP | Functional programming on .NET        |
| OCaml       | Compiled             | Systems and language tooling      | Compilers, theorem tools, backend services | Functional      | Typed functional performance          |
| Clojure     | VM/JIT               | Functional Lisp on JVM            | Data pipelines, backend, tooling           | Functional      | Immutable data-centric applications   |
| Scheme      | Interpreted/compiled | Education and language research   | Teaching, research, scripting              | Functional      | Learning language concepts            |
| Common Lisp | Compiled/interpreted | Symbolic and dynamic systems      | AI legacy, DSLs, automation                | Multi-paradigm  | Metaprogramming and dynamic workflows |
| Prolog      | Interpreted          | Logic programming                 | Expert systems, symbolic reasoning         | Logic           | Rule-based inference systems          |

## 5) Mobile, Cross-Platform, and UI-Centric

| Language          | Type                     | Primary Use                   | Typical Domains                        | Paradigm    | Best For                               |
|-------------------|--------------------------|-------------------------------|----------------------------------------|-------------|----------------------------------------|
| Dart              | JIT/AOT                  | Cross-platform UI development | Flutter mobile, desktop, web           | OOP         | Single codebase apps across platforms  |
| Visual Basic .NET | VM/JIT                   | Business app development      | Internal tools, legacy enterprise apps | OOP         | Maintaining legacy VB business systems |
| QML + JavaScript  | Interpreted/compiled mix | Declarative UI with Qt        | Embedded UI, desktop apps              | Declarative | Qt-based cross-platform interfaces     |

## 6) Systems, Hardware, and Low-Level Domains

| Language                | Type                 | Primary Use                      | Typical Domains                            | Paradigm             | Best For                                |
|-------------------------|----------------------|----------------------------------|--------------------------------------------|----------------------|-----------------------------------------|
| Zig                     | Compiled             | Modern systems programming       | Tooling, embedded, performance software    | Procedural           | C-like control with safer tooling       |
| Ada                     | Compiled             | High-assurance systems           | Aerospace, defense, transport              | Structured, OOP      | Safety-critical software                |
| Fortran                 | Compiled             | Numerical and HPC workloads      | Scientific simulation, weather, physics    | Procedural           | Legacy and modern HPC numerical kernels |
| COBOL                   | Compiled             | Business transaction processing  | Banking, insurance, government             | Procedural           | Mainframe batch and transaction systems |
| Assembly (x86/ARM/etc.) | Assembled            | Hardware-near programming        | Firmware, boot code, optimization hotspots | Low-level imperative | Direct CPU-level control                |
| VHDL                    | Compiled/synthesized | Hardware design                  | FPGA/ASIC design                           | HDL, concurrent      | Digital circuit modeling                |
| Verilog/SystemVerilog   | Compiled/synthesized | Hardware design and verification | FPGA/ASIC, chip verification               | HDL                  | RTL design and hardware verification    |

## 7) Web, Data, and Markup Adjacent Languages (Common in Dev Work)

| Language                 | Type           | Primary Use                    | Typical Domains                   | Paradigm         | Best For                           |
|--------------------------|----------------|--------------------------------|-----------------------------------|------------------|------------------------------------|
| HTML                     | Markup         | Document structure             | Web pages, UI layout              | Declarative      | Semantic content structure         |
| CSS                      | Style language | Visual presentation            | Web styling, responsive design    | Declarative      | Web UI styling and layouts         |
| XML                      | Markup         | Structured data representation | Config, data exchange, documents  | Declarative      | Interoperable structured documents |
| JSON                     | Data format    | Data interchange               | APIs, config, messaging           | Declarative data | Lightweight data transport         |
| YAML                     | Data format    | Human-readable configuration   | CI/CD, infra config, app settings | Declarative data | Readable configuration files       |
| TOML                     | Data format    | Configuration                  | Tooling config files              | Declarative data | Predictable typed configuration    |
| GraphQL (query language) | Declarative    | API data querying              | Web/mobile APIs                   | Declarative      | Flexible client-driven API reads   |

## 8) Specialized and Emerging

| Language | Type                    | Primary Use                           | Typical Domains                 | Paradigm                 | Best For                        |
|----------|-------------------------|---------------------------------------|---------------------------------|--------------------------|---------------------------------|
| Solidity | Compiled (EVM bytecode) | Smart contract development            | Blockchain apps, DeFi, NFTs     | OOP-like, contract-based | Ethereum smart contracts        |
| Move     | Compiled (bytecode)     | Resource-safe smart contracts         | Aptos/Sui blockchain ecosystems | Resource-oriented        | Secure asset-centric contracts  |
| Cairo    | Compiled                | STARK proof-compatible contracts      | zk-rollups, Starknet apps       | Contract-oriented        | Zero-knowledge smart contracts  |
| GDScript | Interpreted             | Game scripting                        | Godot game development          | Python-like scripting    | Fast gameplay logic iteration   |
| Haxe     | Transpiled/compiled     | Multi-target app and game development | Web, game, cross-platform apps  | OOP                      | Single codebase to many targets |

## Notes

- "All programming languages" is practically unbounded, so this index focuses on widely used and academically important languages.
- You can extend this file over time by adding rows for niche DSLs or ecosystem-specific languages.
- Suggested maintenance pattern: keep this file as the master index and create topic-specific deep dives in separate docs.
