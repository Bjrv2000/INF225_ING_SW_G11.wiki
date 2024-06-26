## Issue de Calidad: Duplicación de Strings

### Descripción del Problema

Se ha identificado un issue de calidad en el código donde el string `"tematica no encontrada"` se repite específicamente 4 veces.

### Severidad

La duplicación de strings en el código puede complicar y hacer propenso a errores el proceso de refactorización. La severidad de este issue es **alta**, debido a las siguientes razones:

1. **Mantenimiento Complicado**: Cualquier cambio en el literal debe propagarse en todas sus apariciones, incrementando el riesgo de errores e inconsistencias.
2. **Propenso a Errores**: La duplicación de cadenas puede llevar a errores difíciles de detectar y corregir.
3. **Consistencia**: Mantener la consistencia en todas las apariciones del string duplicado es un desafío, lo que puede causar comportamientos inesperados en el software.

### Recomendacion de SonarCloud

![solv1](https://github.com/Bjrv2000/INF225_ING_SW_G11/assets/118021806/3c8fcb94-d123-420c-91ba-a9c4e3dc6216)

En general es crear una variable que contenga el string y repetirla en las partes del codigo que son necesarias


### Solucion Implementada

Para abordar este issue, se recomienda:

1. **Definir una Constante**: Crear una constante para el string `"tematica no encontrada"` y utilizar esta constante en lugar de duplicar el literal.
   
   ```python
   TEMATICA_NO_ENCONTRADA = "tematica no encontrada"
