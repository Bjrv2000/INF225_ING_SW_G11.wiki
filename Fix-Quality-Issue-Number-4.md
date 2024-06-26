## Issue de Calidad: Duplicación de Strings

### Descripción del Problema

Se ha identificado un issue de calidad en el código donde el string `"tematica no encontrada"` se repite específicamente 4 veces.

### Severidad

La duplicación de strings en el código puede complicar y hacer propenso a errores el proceso de refactorización. La severidad de este issue es **alta**, debido a las siguientes razones:

1. **Mantenimiento Complicado**: Cualquier cambio en el literal debe propagarse en todas sus apariciones, incrementando el riesgo de errores e inconsistencias.
2. **Propenso a Errores**: La duplicación de cadenas puede llevar a errores difíciles de detectar y corregir.
3. **Consistencia**: Mantener la consistencia en todas las apariciones del string duplicado es un desafío, lo que puede causar comportamientos inesperados en el software.