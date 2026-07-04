# Taller Práctico – Organización modular de un sistema orientado a objetos en Python

- **Estudiante:** Joselyn Yomaira Fuentes Rosero
- **Asignatura:** Programación Orientada a Objetos
- **Actividad:** Semana 6 – Organización modular de un sistema orientado a objetos en Python

## Descripción del sistema

Este proyecto implementa una versión mejorada del sistema `restaurante_app` para
**Mariscos El Puerto**, un restaurante especializado en mariscos y comida marinera, aplicando los principios fundamentales de la
Programación Orientada a Objetos: **herencia**, **encapsulación** y **polimorfismo**. El
sistema representa los productos disponibles mediante una clase padre `Producto` y dos
clases hijas especializadas, `Platillo` y `Bebida`. Un servicio `Restaurante` administra la
lista de productos registrados y permite mostrar el menú completo en consola.

El programa crea dos platillos y dos bebidas propios de este restaurante, los registra y
muestra su información utilizando el mismo método (`mostrar_informacion()`), evidenciando
cómo cada tipo de objeto responde de forma distinta a la misma llamada.

## Estructura del proyecto

```
restaurante_app/
├── modelos/
│   ├── __init__.py
│   ├── producto.py      # Clase padre Producto
│   ├── platillo.py       # Clase hija Platillo
│   └── bebida.py         # Clase hija Bebida
├── servicios/
│   ├── __init__.py
│   └── restaurante.py    # Clase de servicio Restaurante
└── main.py                # Punto de arranque del programa
```

- **`modelos/producto.py`**: define la clase `Producto`, con los atributos comunes a
  cualquier producto del restaurante: `nombre`, `__precio` (encapsulado) y `disponible`.
- **`modelos/platillo.py`**: define la clase `Platillo`, que hereda de `Producto` y agrega
  los atributos propios `tipo_platillo` (tipo de platillo) y `tiempo_preparacion_minutos` (tiempo de preparación (minutos)).
- **`modelos/bebida.py`**: define la clase `Bebida`, que hereda de `Producto` y agrega los
  atributos propios `volumen_ml` (volumen (ml)) y `es_alcoholica` (si es alcohólica).
- **`servicios/restaurante.py`**: define la clase `Restaurante`, encargada de almacenar los
  productos en una lista y mostrar el menú completo.
- **`main.py`**: crea los objetos, los registra en el restaurante y muestra los resultados
  en consola.

## Relación de herencia aplicada

Se aplicó una relación de herencia simple entre una clase general y dos clases
especializadas:

```
Producto
├── Platillo
└── Bebida
```

`Platillo` y `Bebida` heredan de `Producto` los atributos `nombre`, `__precio` y
`disponible`, reutilizándolos mediante `super().__init__()` en sus respectivos
constructores, y cada una agrega únicamente los atributos que le son propios, razonando qué
información pertenece a la clase padre y cuál es exclusiva de cada clase hija.

## Atributo encapsulado

El atributo `__precio` de la clase `Producto` está encapsulado (nombre con doble guion
bajo). No se accede ni se modifica directamente desde fuera de la clase; en su lugar se
utilizan los métodos:

- `obtener_precio()`: devuelve el valor actual del precio.
- `cambiar_precio(nuevo_precio)`: valida que el nuevo precio sea mayor a cero antes de
  asignarlo; si no lo es, rechaza el cambio y muestra un mensaje de error.

## Método utilizado para demostrar polimorfismo

El método `mostrar_informacion()`, definido inicialmente en `Producto`, es sobrescrito en
`Platillo` y en `Bebida` para mostrar información específica de cada tipo de producto. En
`servicios/restaurante.py`, el método `mostrar_menu()` recorre la lista de productos
registrados y llama a `producto.mostrar_informacion()` sobre cada uno; aunque la llamada es
la misma para todos los objetos, cada uno ejecuta su propia versión del método según su
clase real (Platillo o Bebida), lo que evidencia el polimorfismo.

## Reflexión

Organizar el proyecto en módulos separados me permitió entender con claridad qué información pertenece a cualquier producto del restaurante y qué información es exclusiva de un platillo marinero o de una bebida. La herencia evitó que repitiera el nombre, el precio y la disponibilidad en cada clase, mientras que encapsular el precio me obligó a pensar en validaciones antes de modificar un dato sensible del negocio. El polimorfismo, por su parte, me permitió mostrar el menú completo sin necesidad de preguntar primero qué tipo de producto era cada objeto.

## Ejecución del programa

Desde la carpeta raíz del proyecto:

```bash
cd restaurante_app
python3 main.py
```
