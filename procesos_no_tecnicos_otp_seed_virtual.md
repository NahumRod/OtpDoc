# Procesos (no técnicos) — OTP con “seed virtual” y HSM (Cloud)

Este documento explica **cómo funciona el sistema** a nivel de **proceso**, sin entrar en detalles técnicos de APIs, clases o nombres internos.
Incluye **diagramas de flujo** para cada proceso clave.

> Nota: Los diagramas están en **Mermaid**. Si tu visor Markdown no renderiza Mermaid, puedes pegarlos en un visor compatible (GitHub/GitLab o un editor Mermaid).

---

## Glosario (en lenguaje de proceso)

- **Gestor de llaves (Admin / Operación):** módulo/servicio que **crea, rota y da de baja** llaves.
- **Servicio OTP (Runtime):** módulo/servicio que **genera y valida** códigos OTP.
- **Llave individual (Por usuario):** cada usuario tiene su propia llave.
- **Llave compartida:** todos comparten una llave; el sistema “personaliza” el código por usuario en el cálculo.
- **Pepper:** un secreto adicional controlado por tu organización, usado para reforzar el cálculo.
- **OTP:** código de un solo uso (HOTP por contador, TOTP por tiempo).

---

# 1) Proceso: Alta de OTP para un usuario (Provisionamiento)

**Objetivo:** dejar listo a un usuario para usar OTP.  
**Entrada:** `userId` + el modo elegido (**Llave individual** o **Llave compartida**).  
**Salida:** el usuario queda “habilitado” para generar/validar OTP.

### Diagrama de proceso (alto nivel)

```mermaid
flowchart TD
  A["Inicio: Solicitar alta de OTP para usuario"] --> B["Elegir estrategia: llave individual o compartida"]
  B --> C{"¿Llave individual?"}
  C -- "Sí" --> D["Crear/asegurar llave individual del usuario"]
  D --> E["Marcar al usuario como habilitado con llave individual"]
  C -- "No" --> F["Crear/asegurar llave compartida del sistema"]
  F --> G["Marcar al usuario como habilitado con llave compartida"]
  E --> H["Fin: Usuario listo para OTP"]
  G --> H
```

### Detalle paso a paso (sin tecnicismos)
1) Un operador o proceso interno pide “activar OTP” para un usuario.
2) Se define si ese usuario usará:
   - **Llave individual** (mayor aislamiento, más costo/operación), o
   - **Llave compartida** (más eficiente, más simple de operar).
3) El Gestor de llaves se asegura de que la llave necesaria exista:
   - si es individual: se crea/asegura la llave del usuario,
   - si es compartida: se crea/asegura la llave global.
4) Se registra que el usuario está habilitado para OTP y con qué estrategia.
5) El Servicio OTP ya puede generar/verificar OTP para ese usuario.

---

# 2) Proceso: Generar un OTP (TOTP o HOTP)

## 2.1 Generar TOTP (por tiempo)

**Idea:** el código cambia cada cierto periodo (por ejemplo cada 30 segundos).

```mermaid
flowchart TD
  A["Inicio: Solicitar TOTP para usuario"] --> B["Verificar que el usuario está habilitado"]
  B --> C["Determinar el “bloque de tiempo” actual"]
  C --> D["Calcular OTP usando: llave + usuario + pepper + tiempo"]
  D --> E["Entregar OTP (por canal: email/sms/push o respuesta interna)"]
  E --> F["Fin"]
```

### Detalle paso a paso
1) El Servicio OTP recibe una solicitud para generar un TOTP.
2) Valida que el usuario **esté habilitado** y no esté bloqueado.
3) Calcula el “bloque de tiempo” vigente (por ejemplo, el intervalo actual de 30 segundos).
4) Calcula el OTP usando:
   - la llave que corresponde al usuario (individual o compartida),
   - el identificador del usuario (para que el OTP sea “propio” del usuario),
   - el pepper (secreto interno),
   - el bloque de tiempo.
5) Entrega el OTP al siguiente paso del negocio (por ejemplo, enviar SMS/email/push).

---

## 2.2 Generar HOTP (por contador)

**Idea:** el código cambia cada vez que se genera/consume, usando un contador por usuario.

```mermaid
flowchart TD
  A["Inicio: Solicitar HOTP para usuario"] --> B["Verificar que el usuario está habilitado"]
  B --> C["Leer contador actual del usuario"]
  C --> D["Calcular OTP usando: llave + usuario + pepper + contador"]
  D --> E["Incrementar contador del usuario"]
  E --> F["Entregar OTP"]
  F --> G["Fin"]
```

### Detalle paso a paso
1) El Servicio OTP recibe solicitud de generar HOTP.
2) Confirma habilitación del usuario.
3) Lee el contador actual del usuario.
4) Genera el OTP combinando llave + usuario + pepper + contador.
5) Incrementa el contador (para que el siguiente HOTP sea distinto).
6) Entrega el OTP.

---

# 3) Proceso: Validar un OTP (TOTP o HOTP)

## 3.1 Validar TOTP (por tiempo)

```mermaid
flowchart TD
  A["Inicio: Usuario envía TOTP"] --> B["Verificar que el usuario está habilitado"]
  B --> C["Calcular bloque de tiempo actual"]
  C --> D["Probar OTP esperado para el bloque actual"]
  D --> E{"¿Coincide?"}
  E -- "Sí" --> F["Aceptar y registrar verificación"]
  E -- "No" --> G["Probar bloques cercanos (tolerancia)"]
  G --> H{"¿Coincide en algún bloque cercano?"}
  H -- "Sí" --> F
  H -- "No" --> I["Rechazar"]
  F --> J["Fin"]
  I --> J
```

### Detalle paso a paso
1) El usuario envía un código.
2) El sistema valida que el usuario esté habilitado.
3) El sistema calcula el bloque de tiempo actual y, opcionalmente, uno anterior y uno siguiente (tolerancia).
4) Genera el OTP esperado para esos bloques.
5) Si coincide: aprueba.
6) Si no coincide: rechaza.

> Recomendación de proceso: agregar **anti-replay** (no aceptar el mismo bloque de tiempo dos veces para el mismo usuario en flujos sensibles).

---

## 3.2 Validar HOTP (por contador con “ventana”)

```mermaid
flowchart TD
  A["Inicio: Usuario envía HOTP"] --> B["Verificar que el usuario está habilitado"]
  B --> C["Leer contador actual del usuario"]
  C --> D["Probar OTP esperado con el contador actual"]
  D --> E{"¿Coincide?"}
  E -- "Sí" --> F["Aceptar y avanzar contador"]
  E -- "No" --> G["Probar contadores siguientes (ventana look-ahead)"]
  G --> H{"¿Coincide en alguno?"}
  H -- "Sí" --> F["Avanzar contador al siguiente del match"]
  H -- "No" --> I["Rechazar"]
  F --> J["Fin"]
  I --> J
```

### Detalle paso a paso
1) Usuario envía un código.
2) Sistema valida habilitación.
3) Lee el contador actual.
4) Si no coincide con el contador actual, prueba algunos contadores siguientes (para tolerar desincronización).
5) Si encuentra match, acepta y ajusta el contador.
6) Si no, rechaza.

---

# 4) Proceso: Dar de baja / Revocar

Hay dos niveles de acciones, con significados distintos:

- **Bloquear usuario para OTP (operativo):** el usuario ya no puede generar/validar OTP.
- **Dar de baja una llave (criptográfico/infra):** se deshabilita o retira la llave que se usa para calcular OTP.

## 4.1 Dar de baja al usuario (recomendado como primera respuesta)

```mermaid
flowchart TD
  A["Inicio: Solicitar baja OTP de usuario"] --> B["Marcar usuario como DESHABILITADO para OTP"]
  B --> C["Runtime: cualquier intento de OTP será rechazado"]
  C --> D["Fin"]
```

### Detalle
1) Se marca al usuario como “no habilitado”.
2) El Servicio OTP, al resolver el estado del usuario, rechaza generación/validación.

Esto aplica igual para llave individual y compartida, y es lo más seguro para “parar” rápido.

---

## 4.2 Dar de baja la llave de un usuario (solo en llave individual)

```mermaid
flowchart TD
  A["Inicio: Revocar llave individual"] --> B["Deshabilitar la llave del usuario"]
  B --> C["Marcar al usuario como REVOKED para OTP"]
  C --> D["Fin"]
```

### Detalle
1) Se deshabilita la llave individual del usuario (infra).
2) Se marca el usuario como revocado (operativo).
3) A partir de ahí, el usuario no podrá generar/validar OTP.

---

## 4.3 En llave compartida: revocar usuario sin tocar la llave global

```mermaid
flowchart TD
  A["Inicio: Revocar usuario en llave compartida"] --> B["Marcar al usuario como REVOKED para OTP"]
  B --> C["No tocar llave global (evitar impactar a todos)"]
  C --> D["Fin"]
```

### Detalle
- En estrategia compartida, la llave es de todos. Revocar a un usuario **no debe** afectar a otros.
- Se revoca por estado del usuario.

---

# 5) Proceso: Rotación de llaves

## 5.1 Rotación en llave individual (por usuario)

```mermaid
flowchart TD
  A["Inicio: Rotar llave del usuario"] --> B["Crear nueva versión de la llave del usuario"]
  B --> C["Asignar nueva versión como activa"]
  C --> D["Opcional: mantener la anterior un tiempo"]
  D --> E["Fin"]
```

## 5.2 Rotación en llave compartida (global)

```mermaid
flowchart TD
  A["Inicio: Rotar llave compartida"] --> B["Crear nueva versión de la llave global"]
  B --> C["Marcar nueva como activa"]
  C --> D["Guardar la anterior como “previa” (ventana de gracia)"]
  D --> E["Runtime valida con: activa + previas"]
  E --> F["Fin"]
```

---

# 6) Proceso: Selección automática de estrategia (switch efectivo)

El usuario “queda marcado” al provisionar y el runtime actúa en consecuencia.

```mermaid
flowchart TD
  A["Inicio: Runtime necesita generar/validar OTP"] --> B["Leer estado del usuario (habilitado + modo)"]
  B --> C{"¿Modo llave individual?"}
  C -- "Sí" --> D["Usar llave individual del usuario"]
  C -- "No" --> E["Usar llave compartida del sistema"]
  D --> F["Calcular OTP con seed virtual"]
  E --> F
  F --> G["Fin"]
```

**Punto clave:** el runtime **no recibe el modo como parámetro**; lo toma del estado de negocio del usuario.

---

# 7) Recomendaciones de proceso (no técnicas)

- Definir quién puede ejecutar:
  - altas/bajas (operación),
  - rotaciones (seguridad/infra),
  - revocaciones por incidente.
- Definir tiempos:
  - periodo TOTP (30s típico),
  - ventana de tolerancia (drift),
  - ventana HOTP (look-ahead).
- Definir estrategia por segmento:
  - usuarios VIP/compliance → llave individual,
  - usuarios estándar → llave compartida.
- Registrar auditoría:
  - quién activó/desactivó,
  - cuándo se rotó,
  - motivos de revocación.

---
