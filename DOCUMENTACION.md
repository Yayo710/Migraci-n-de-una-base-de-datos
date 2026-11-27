# RECUPERACION DE UN SGBD

# Práctica 2: Migración de una base de datos en MariaDB

---

**Autor:** De Jesús Rodríguez Àngel Miguel
**Fecha:** 26 de noviembre de 2026  
**Carrera:** Ingenieria en sistemas computacionales. _Semestre 5_

> _El presente documento presenta el desarrollo de la práctica documentando los comandos desarrollados para una migración de la base de datos **Biblioteca** de forma exitosa._

---

## Paso 1. Crear la base de datos de origen

![captura1](./img/Imagen%20pegada.png)

Inicializamos el software **mariadb** para crear una nueva base de datos llamada _"biblioteca"_ en la cual hacemos una inserción de datos en las siguientes tablas: `autores`,`libros`. Acto seguido creamos una vista llamada `v_libros_autor` en el que se mostrara el titulo del libro, su año y el autor concatenando las tablas previas de forma visual al ejecutar la consulta.

## Paso 2. Registrar los datos del origen (para comparar después)

![captura2](<./img/Imagen%20pegada%20(2).png>)
Al ejecutar este comando inicializamos mariadb con usuario root para hacer una consulta con la función `COUNT()` que al añadir `*` selecciona todos los datos para contar de acuerdo al campo seleccionado, en este caso hacemos dos: uno para autores y otro para libros.
La tercer indicación muestra el **_Checksum_** de ambos campos.

> `Checksum` es un valor corto calculado a partir de un conjunto de datos para comprobar si sufriran cambios accidentales o daños al transmitirlos.

## Paso 3. Hacer un respaldo de seguridad antes de migrar

![captura3](<./img/Imagen%20pegada%20(3).png>)

El primer comando usa la función de mariadb `dump` el cual hace un volcado con los datos necesarios para almacenar las instrucciones necesarias para recrear la base de datos desde cero. Para ello es necesario iniciar sesión como root, elegir la base de datos y con la redirección de salida `>` le indicamos a la terminal que no muestre todo ese archivo en pantalla, si no que lo almacene en el archivo indicado, en este caso: _respaldo_previo.sql_.

> Aqui estamos cumpliendo con la regla de oro: **siempre** se respalda antes de migrar.

## Paso 4. Exportar la base de datos

![captura4](<./img/Imagen%20pegada%20(4).png>)

Ahora hacemos una exportación mediante un archivo que indica que almacenara los `triggers`, `routines`, `transaction` y `events`.

## Paso 5. Crear la base de datos de destino

![captura5](<./img/Imagen%20pegada%20(5).png>)

Aqui simplemente creamos la nueva base de datos, la cual será el destino de la migración.

## Paso 6. Importar en el destino

![captura6](<./img/Imagen%20pegada%20(6).png>)

Por fin, el protagonista de los pasos, aquí metemos los datos previos preparados.

## Paso 7. Validar la migración

### 7.1 Comparar conteos y checksum

![captura7](<./img/Imagen%20pegada%20(7).png>)

### 7.2 Verificar que la vista funciona

![captura8](<./img/Imagen%20pegada%20(8).png>)

**Resultado esperado:** los mismos 4 libros con su autor.

### 7.3 Verificar la integridad referencial

![captura9](<./img/Imagen%20pegada%20(9).png>)

Este error de clave foranea confirma que la restricción también se migró.

### 7.4 Verificar la estructura

![captura10](<./img/Imagen%20pegada%20(10).png>)

## Paso 8. Registrar el resultado

Completa esta tabla:

| Comprobación                    | Origen     | Destino    | ¿Coincide? |
| ------------------------------- | ---------- | ---------- | ---------- |
| Filas en `autores`              | 3          | 3          | Si         |
| Filas en `libros`               | 4          | 4          | Si         |
| Checksum `autores`              | 4192191419 | 4192191419 | Si         |
| Checksum `libros`               | 1759993422 | 1759993422 | Si         |
| Vista `v_libros_autor` funciona | Sí         | Sí         | Si         |
| Clave foránea activa            | Sí         | Si         | Si         |

Si todo coincide, la migración fue exitosa.

---

## Preguntas y respuestas a las siguientes preguntas

1. ¿Por qué se hace un respaldo antes de migrar?
   > Porque es necesario tener una red de seguridad, por si llega a fallar algo, tener una base donde se respalden los datos que se puedan corromper o borrar.
2. ¿Para qué sirve la opción `--single-transaction`?
   > Sirve para hacer una copia de seguridad consistente de tablas transaccionales.
3. ¿Qué diferencia hay entre exportar con y sin `--databases`?
   Para que el archivo no cree ni use la base de datos original.
4. ¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?
   > La prueba de checksum y la integridad referencial.
5. Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?
   > Ejecutas mysqldump en el servidor de destino apuntando al servidor de origen con la opción -h (y -P si usa un puerto distinto al 3306). El archivo .sql se guarda directo en el destino.
