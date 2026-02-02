# manejo-herramientas
# Manejo de errores en programación

El manejo de errores es una parte fundamental de la programación, ya que permite que los programas reaccionen de manera controlada ante situaciones inesperadas como datos incorrectos, fallos del sistema o problemas de cálculo.

Además de las aserciones (assert) y los bloques try–except, existen otras herramientas que permiten manejar errores de forma más estructurada y segura.

## Otras herramientas para el manejo de errores

### 1. Excepciones personalizadas
Las excepciones personalizadas permiten crear errores propios que representen situaciones específicas del programa. Esto hace que el código sea más claro y fácil de mantener.

Ejemplo:
Se puede crear una excepción llamada ErrorDivision para indicar que ocurrió un problema específico al dividir.

### 2. Logging
El logging permite registrar los errores en un archivo o en consola para poder analizarlos después. A diferencia de un simple print, el logging guarda un historial de lo ocurrido.

Se utiliza mucho en aplicaciones grandes, servidores y programas que deben ser monitoreados.

### 3. Validación de datos
Antes de ejecutar una operación, se pueden validar los datos de entrada para evitar que el error ocurra. Por ejemplo, revisar que los valores sean números o que no estén vacíos.

Esto reduce la cantidad de errores en tiempo de ejecución.

---

## Conclusión
El uso de herramientas como excepciones personalizadas, logging y validación de datos permite que los programas sean más seguros, confiables y fáciles de depurar. Un buen manejo de errores evita que el programa se detenga de forma inesperada y mejora la experiencia del usuario.
```python
import logging

# Configuración del logging
logging.basicConfig(level=logging.ERROR, format="%(asctime)s - %(levelname)s - %(message)s")

# Excepción personalizada
class ErrorDivision(Exception):
    pass

def division_segura(a, b):
    try:
        # Validación de datos
        if not isinstance(a, (int, float)) or not isinstance(b, (int, float)):
            raise TypeError("Los valores deben ser números.")
        if b == 0:
            raise ErrorDivision("No se puede dividir entre cero.")

        resultado = a / b
        print(f"El resultado de la división es: {resultado}")

    except ErrorDivision as e:
        logging.error(e)
        print(e)

    except TypeError as e:
        logging.error(e)
        print(e)

    except Exception as e:
        logging.error(e)
        print("Ocurrió un error inesperado.")

    else:
        print("La operación se realizó correctamente.")

    finally:
        print("Fin del intento de división.")

# Casos de prueba
print("Caso 1: División normal")
division_segura(10, 2)

print("\nCaso 2: División entre cero")
division_segura(10, 0)

print("\nCaso 3: Entrada inválida")
division_segura(10, "a")
