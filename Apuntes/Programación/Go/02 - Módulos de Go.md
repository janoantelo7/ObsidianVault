---
tags:
  - golang
---
`go.mod` é o archivo raíz que define un módulo (proxecto) en Go. Especifica o nombre do módulo, a versión mínima de Go e as dependencias.
- É similar a un `pyproject.toml` en Python.

A estructura é a siguiente:
```mod
module <nombre> # Define a ruta base para importar paquetes internos do proyecto
  
go <version> # Version de Go usada polo proyecto
```

Hai un par de comandos claves que son:
- `go get <paquete>`: añade unha dependencia.
- `go mod tidy`: sincroniza `go.mod` e `go.sum` cos import reales do código.
