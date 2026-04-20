
# 𝙁𝙖𝙨𝙝𝙞𝙤𝙣𝘿𝘽 - Sistema de Gestión para Moda

# Descripción General

FashionDB es un sistema de base de datos diseñado para gestionar los procesos de una empresa de moda. Permite administrar colecciones, prendas, diseñadores, materiales, órdenes de producción, talleres, inventario y ventas.

## Estructura del Repositorio

```
repositorio/
    fashiondb.sql       -- Base de datos principal con tablas y datos
    README.md           -- Documentación del proyecto
```

## Base de Datos

El archivo `fashiondb.sql` contiene la estructura completa de la base de datos con las siguientes tablas:

| Tabla | Descripción |
|---|---|
| `colecciones` | Colecciones por temporada y concepto |
| `prendas` | Prendas registradas con línea y diseñador |
| `disenadores` | Información de los diseñadores |
| `materiales` | Materiales con su composición textil |
| `ordenesproduccion` | Órdenes de producción con estado |
| `talleres` | Talleres asignados a órdenes de producción |
| `inventario` | Prendas disponibles por tienda y talla |
| `ventas` | Registro de ventas por tienda y fecha |
| `patrones` | Moldes digitales de las prendas |

## Instrucciones de Uso

### Requisitos

- MySQL o MariaDB
- MySQL Workbench u otro cliente SQL

### Pasos para ejecutar

1. Abrir MySQL Workbench y conectarse al servidor
2. Abrir una pestaña de consulta con `Ctrl + T`
3. Cargar y ejecutar el archivo `fashiondb.sql` para crear la base de datos
4. Verificar con `SHOW TABLES;` que todas las tablas fueron creadas

## Módulos Implementados

### 1. Procedimientos Almacenados

| Procedimiento | Descripción |
|---|---|
| `CrearNuevaColeccion` | Crea una nueva colección con temporada y concepto |
| `RegistrarDiseñoPrenda` | Registra una prenda nueva con su material |
| `GenerarOrdenProduccion` | Crea una orden de producción |
| `AsignarTallerConfeccion` | Asigna un taller a una orden de producción |
| `ActualizarInventarioTienda` | Distribuye prendas terminadas a las tiendas |

### Ejemplo de uso

```sql
-- Crear una colección
CALL CrearNuevaColeccion('C010', 'Brisa de Verano', 'Verano 2025', 'Inspirada en playas');

-- Registrar una prenda con material
CALL RegistrarDiseñoPrenda(11, 'Blusa Primaveral', 'Casual', 6, 'Algodón Pima', '100% Algodón');
```

### 2. Vistas

| Vista | Descripción |
|---|---|
| `V_InventarioPorTienda` | Inventario actual por tienda, prenda y talla |
| `V_ColeccionesActivas` | Colecciones activas con sus prendas |
| `V_EstadisticasVentas` | Estadísticas de ventas por tienda y fecha |
| `V_OrdenesProduccionActivas` | Órdenes de producción en proceso |
| `V_RendimientoTalleres` | Rendimiento de talleres por tiempo y calidad |

## Ejemplo de uso

```sql
-- Ver inventario por tienda
SELECT * FROM V_InventarioPorTienda;

-- Ver órdenes activas
SELECT * FROM V_OrdenesProduccionActivas;
```

Autor

**Estudiante:** William Osorno
**Curso:** Base de Datos Avanzado
**Fecha:** 2026
