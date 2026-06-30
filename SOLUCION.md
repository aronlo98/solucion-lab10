# SOLUCION.md - Laboratorio 10 (Versión Corta 30-40 min)

Este documento contiene la solución completa para el Laboratorio 10.

---

## Ejercicio 1: Caja Blanca (Evaluador de Créditos)

### 1.1) Cálculo de Complejidad Ciclomática
1. `edad < 18`
2. `salario < 1000`
3. `tieneDeudas`
4. `salario < 2000`
5. `montoPrestamo > (salario * 3)`

- **Fórmula:** Complejidad Ciclomática (V(G)) = Nodos de Decisión + 1
- **Resultado:** 5 + 1 = **6**

### 1.2) Caminos Independientes y Casos de Prueba Teóricos
1. **Camino 1:** Inicio -> B(Sí) -> Retorna `RECHAZADO_EDAD`
   - CP: edad=17
2. **Camino 2:** Inicio -> B(No) -> D(Sí) -> Retorna `RECHAZADO_SALARIO`
   - CP: edad=25, salario=900
3. **Camino 3:** Inicio -> B(No) -> D(No) -> F(Sí) -> G(Sí) -> Retorna `RECHAZADO_DEUDAS`
   - CP: edad=25, salario=1500, tieneDeudas=true
4. **Camino 4:** Inicio -> B(No) -> D(No) -> F(Sí) -> G(No) -> I(Sí) -> Retorna `RECHAZADO_MONTO`
   - CP: edad=25, salario=2500, tieneDeudas=true, monto=8000
5. **Camino 5:** Inicio -> B(No) -> D(No) -> F(No) -> I(Sí) -> Retorna `RECHAZADO_MONTO`
   - CP: edad=25, salario=2500, tieneDeudas=false, monto=8000
6. **Camino 6:** Inicio -> B(No) -> D(No) -> F(No) -> I(No) -> Retorna `APROBADO`
   - CP: edad=25, salario=2500, tieneDeudas=false, monto=5000
*(Nota: El Camino 6 también se puede alcanzar pasando por F(Sí) -> G(No) -> I(No). Cualquiera es válido como camino de APROBADO).*

### 1.3) Resolución en Código (JUnit 5) - `EvaluadorCreditoTest.java`
*(Se provee testCamino1 y testCamino6 pre-resueltos en el código base del alumno)*

```java
    @Test
    public void testCamino2_RechazadoSalario() {
        assertEquals("RECHAZADO_SALARIO", evaluador.evaluarCredito(25, 900, false, 5000));
    }

    @Test
    public void testCamino3_RechazadoDeudas() {
        assertEquals("RECHAZADO_DEUDAS", evaluador.evaluarCredito(25, 1500, true, 5000));
    }
    
    @Test
    public void testCamino4_RechazadoMontoConDeudas() {
        assertEquals("RECHAZADO_MONTO", evaluador.evaluarCredito(25, 2500, true, 8000));
    }

    @Test
    public void testCamino5_RechazadoMontoSinDeudas() {
        assertEquals("RECHAZADO_MONTO", evaluador.evaluarCredito(25, 2500, false, 8000));
    }
```

---

## Ejercicio 2: Caja Negra (Validador de Registro)

### 2.1) Tabla de Clases de Equivalencia

| Campo | Clases de Equivalencia Válidas | Clases de Equivalencia Inválidas |
|-------|--------------------------------|----------------------------------|
| Nombre | Cualquier cadena no vacía | Cadena vacía o nula |
| Email | Contiene '@' | No contiene '@' o es nulo |
| Edad | >= 18 | < 18 |
| Tipo de Documento | "DNI" o "CE" | Cualquier otro valor o nulo |
| Número de Documento | Longitud = 8 | Longitud != 8 o nulo |

### 2.2) Casos de Prueba (Resolución Teórica)
- **CP-V-01:** Juan Perez | juan@test.com | 25 | DNI | 12345678 -> `true`
- **CP-I-01:** (Vacío) | juan@test.com | 25 | DNI | 12345678 -> `false` *(Nombre vacío)*
- **CP-I-02:** Juan Perez | juantest.com | 25 | DNI | 12345678 -> `false` *(Email sin @)*
*(El alumno podría escoger cualquier otra variación inválida como Edad < 18 o DNI < 8)*

### 2.3) Resolución en Código (JUnit 5) - `ValidadorRegistroTest.java`

```java
    @Test
    public void testRegistro_CasoValido_Ideal() {
        assertTrue(validador.registrarUsuario("Juan Perez", "juan@test.com", 25, "DNI", "12345678"));
    }
    
    @Test
    public void testRegistro_CasoInvalido_Uno() { // Ej: Nombre vacío
        assertFalse(validador.registrarUsuario("", "juan@test.com", 25, "DNI", "12345678"));
    }

    @Test
    public void testRegistro_CasoInvalido_Dos() { // Ej: Email sin @
        assertFalse(validador.registrarUsuario("Juan Perez", "juantest.com", 25, "DNI", "12345678"));
    }
```
