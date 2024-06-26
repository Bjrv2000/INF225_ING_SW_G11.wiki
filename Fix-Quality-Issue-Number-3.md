## Descripción del Problema

En el código, se ha identificado que la variable `schema2` ha sido declarada pero no se está utilizando.

## Severidad

Una variable local no utilizada es una variable que ha sido declarada pero no se usa en ningún lugar del bloque de código donde se define. Esto se considera código muerto, contribuyendo a una complejidad innecesaria y generando confusión al leer el código. Por lo tanto, debe eliminarse para mantener la claridad y eficiencia del código.

### Impacto Potencial

Esto puede llevar a:

1. **Disminución de la Legibilidad**: Las variables no utilizadas pueden hacer que el código sea más difícil de leer. Añaden líneas y complejidad extra, distrayendo de la lógica principal del código.
2. **Malentendidos**: Cuando otros desarrolladores leen tu código, pueden preguntarse por qué una variable está declarada pero no se utiliza. Esto puede llevar a confusión e interpretaciones incorrectas sobre la intención del código.
3. **Potencial para Errores**: Si una variable está declarada pero no se utiliza, podría indicar un error o código incompleto. Por ejemplo, si declaraste una variable con la intención de usarla en un cálculo pero luego olvidaste hacerlo, tu programa podría no funcionar como se espera.
4. **Problemas de Mantenimiento**: Las variables no utilizadas pueden hacer que el mantenimiento del código sea más difícil. Si un programador ve una variable no utilizada, podría pensar que es un error e intentar "arreglar" el código, lo que potencialmente podría introducir nuevos errores.
5. **Uso de Memoria**: Aunque los compiladores modernos son lo suficientemente inteligentes como para ignorar las variables no utilizadas, no todos los compiladores lo hacen. En tales casos, las variables no utilizadas ocupan espacio de memoria, llevando a un uso ineficiente de los recursos.

## Recomendación de SonarCloud

![solv2](https://github.com/Bjrv2000/INF225_ING_SW_G11/assets/118021806/a9ebe712-a237-41a8-9373-5f81b1dd44b4)

La solución a este problema es sencilla. Una vez que se asegure de que la variable no utilizada no sea parte de una implementación incompleta que genere errores, solo necesita eliminarla.

## Solución Implementada

Se eliminó `schema2` del código ya que era una variable de prueba.