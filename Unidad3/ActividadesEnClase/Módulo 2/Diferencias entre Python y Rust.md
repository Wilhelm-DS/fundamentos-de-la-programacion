integrantes: 
Fernando de Anda Muñoz 
Guillermo Durán Sevilla 

--------------------------------------------------------------------------
¿Que es Rust y que lo caracteriza?: 
Rust es un lenguaje de programación compilado, multiparadigma y de propósito general, diseñado para ofrecer alto rendimiento y seguridad en la memoria sin usar un recolector de basura

Ejemplos comparativos: 

1.- Hola Mundo:
	Python: 
	![[Pasted image 20261130173406.png]]

	Rust: 
	
![[Captura de pantalla 2026-11-30 173606.png|241]]

¿Cuantas lineas necesita cada uno? 
En python 1, en Rust si lo dejamos como en el ejemplo 3, pero podria ser en una tambien

En Rust, ¿qué crees que significa `fn main()`?
Es una funcion, fn es funcion, main es el nombre 

Dos diferencias que veas: 
	1.- El de python es mas simple
	2.- En Rust tienes que ser mas especifico

2.-Variables:
	Python: 
	![[Pasted image 20261130175420.png]]
	
	Rust: 

![[Captura de pantalla 2026-11-30 175612 2.png|184]]

- ¿Qué palabras usa Rust para crear una variable que Python no usa?
-fn main
-let mut

- Ahora **borra la palabra `mut`** en Rust y vuelve a ejecutar. ¿Qué pasa? Copia la primera línea del mensaje.
error[E0384]: cannot assign twice to immutable variable `x`
-Entendemos que ahora x es inmutable o constante, al querer asignarle un nuevo valor da error 

- ¿Qué crees que significa `mut`?
-mutacion 

3.- Divisón: 
	Python: 
	![[Pasted image 20261130180357.png]]

	Rust: 

![[Pasted image 20261130180633.png|271]]

- ¿Los dos lenguajes dan el mismo resultado en la primera línea?
-No, en Python imprime 3.5 y en Rust imprime 3

- ¿Por qué crees que Rust da otro resultado? (pista: tipos de dato `int` y `float`)
-Queremos pensar que Python si identifica automaticamente entre valores int y float, en python aunque no escribas los puntos decimales entrega un float. Rust no, entrega solo los enteros a menos que escribas los valores como un float y no como un int 

4.- Condicional If:
	Python:
	![[Pasted image 20261130181132.png|222]]

	Rust:

![[Pasted image 20261130181258.png|241]]

- Python usa `:` y sangría para marcar el bloque del `if`. ¿Qué usa Rust?
-Rust solo necesita abrir y cerrar con {}

- ¿Qué símbolo aparece al final de cada instrucción en Rust y no en Python?
- el punto y coma

- Cambia la edad a 20 en los dos y ejecuta. ¿Funcionan igual?
-Ahora ambos ponen mayor de edad, funcionan correctamente 

5.- Ciclo For
	Python: 
	![[Pasted image 20261130181857.png]]

	Rust:

![[Pasted image 20261130182018.png|323]]

- ¿Qué escribe Rust en lugar de `range(1, 4)`?
-solo escribe los numeros sin coma 1..4

- ¿Cuál es el último número que se imprime en cada lenguaje?
-Vuelta 3

- En Rust, ¿para qué sirven las llaves `{}` dentro de `"Vuelta {}"`?
-Queremos pensar que ahi estamos designando donde va a ir el dato i

6.- Ciclo While:
	Python: 
	![[Pasted image 20261130182609.png|224]]

	Rust:

![[Pasted image 20261130182727.png|302]]

- ¿Por qué aquí la variable lleva `mut`? (relaciónalo con el ejercicio 2)
-Porque por cada vuelta a contador se le va a restar 1, entonces deberia ser variable y no constante 

- Escribe dos diferencias con la versión de Python.
-En python nuevamente no hace falta designar mut
-En python no tienes que abrir ni cerrar con {}

7.- Recorrer una lista:
	Python: 
	![[Pasted image 20261130183208.png|273]]

	Rust: 

![[Pasted image 20261130183355.png|309]]

- ¿Qué tan parecidos son los dos programas? ¿Qué cambia?
-Son muy parecidos, tiene como diferencia que en Rust tienes que ser algo mas especifico 

- Agrega un cuarto nombre en los dos y ejecuta.
-Se imprime el nombre debajo de los otros 3 en ambos 

8.- Funciones 
	Python: 
	![[Pasted image 20261130184144.png|244]]

	Rust:

![[Pasted image 20261130184321.png|278]]

- ¿Qué palabra usa cada lenguaje para crear una función?
-Python usa def
-Rust usa fn

- En Rust, después de `nombre` aparece `: &str`. ¿Qué crees que indica? (pista: en Python nunca escribimos el tipo de dato)
-Se trata de un string, python no requiere que especifiques el tipo de dato 

### 1. ¿Qué es Rust?

- ¿Quién lo creó, en qué organización y en qué año salió su versión 1.0?
-Lo creo Graydon Hoare 
-salio el 15 de mayo del 2015
-salio bajo la organizacion de mozilla 
https://www.technologyreview.es/article/breve-historia-de-rust-el-lenguaje-de-programacion-que-ha-destronado-c
- ¿Qué problema querían resolver sus creadores?
-La falta de seguridad de memoria y fallas de concurrencia
https://www.muycomputerpro.com/2023/02/16/rust-software-surgio-resolver-problema-domestico
  

### 2. ¿En qué se usa Rust?

- Menciona **tres empresas o proyectos reales** que usan Rust y para qué lo usan.
-Discord: Reescribio servicios de su infraestructura para eliminar picos de latencia 
https://discord.com/blog/why-discord-is-switching-from-go-to-rust
-Amazon web services: Lo utiliza para el desarrollo de firecracker 
https://aws.amazon.com/es/blogs/aws/firecracker-lightweight-virtualization-for-serverless-computing/
-Kernel de linux: Se utiliza para escribir drivers y componentes del nucleo del sistema operativo 
https://docs.kernel.org/rust/index.html
- ¿En qué tipo de programas se usa más: páginas web, sistemas operativos, videojuegos, inteligencia artificial, otros?
-Se usa para infraestructura y herramientas de alto rendimiento
  

### 3. ¿Rust es más rápido que Python?

- ¿Cuál de los dos ejecuta los programas más rápido?
-Rust, ya que se compila directamente a codigo maquina antes de ejecutarse, ademas que no tiene recolector de basura 
https://blog.jetbrains.com/rust/2025/11/10/rust-vs-python-finding-the-right-balance-between-speed-and-simplicity/
- ¿Por qué? Relaciónalo con lo que vimos en clase: **compilado contra interpretado**.
Un interpretado se va traduciendo a lenguaje maquina en tiempo real, mientras que el compilado hace antes un proceso de traducion a lenguaje maquina

- Si Rust es más rápido, ¿por qué Python se usa tanto? Da dos razones.
-Por su facilidad de uso
-Por su compatibilidad 