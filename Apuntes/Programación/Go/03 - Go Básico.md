---
tags:
  - golang
---
# Estructura básica de un programa en Go (`main.go`)
```go
package main  
  
import "fmt"  
  
func main() {  
    nombre := "jano"  
    fmt.Printf("nombre: %s\n", nombre)  
}
```

- `package main` + `func main()`: Definen un programa executable.
- Visibilidade por capitalización: Non hai `public`/`private`. Mayúscula = exportado/público (`fmt.Println`), minúscula = privado ao paquete.
- Compilador estricto: Imports ou variables locales sin usar son errores de compilación.
- Delcaración corta (`:=`): Declara e infiere o tipo de unha variable dentro de funcións. Go mantén o tipado estático forte, para reasignar usase `=`.
- Impresión por terminal(`fmt`):
	- `fmt.Println(...)`: imprime con espacios e saltao de linea, sin interpretar `%s`/`%d`
	- `fmt.Printf("nombre: %s\n", nombre)`: formatea o texto, pero requiere `\n` manual.
# Declaración de variables
En Go temos as seguintes formas de declarar variables:
- `x := 10` -> Declaración corta con inferencia de tipo. Preferida dentro de funcións. Non funciona fora de funcións.
- `var x int` -> Declara sin valor inicial, asignando o seu **zero value**.
- `var x int64 = 10` -> Útil cando queremos forzar un tipo específico distinto ao inferido por defecto (`int`).
## Zero values
En Go toda variable declarada ten un valor por defecto seguro:
- Números (`int`, `float`): 0
- String: `""`
- bool: `false`
- Punteros, slices, maps, interfaces: `nil`
