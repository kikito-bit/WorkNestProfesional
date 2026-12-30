# Decisiones y correcciones de WorkNest Profesional

Si este archivo contradice al análisis funcional o al diseño técnico, **prevalece este archivo**.
Las decisiones marcadas como PENDIENTE no se deben implementar: hay que preguntar al equipo.

## D-01 Tecnología
Estado: PENDIENTE de validar por el equipo.

- Base de datos: MySQL 8.0.
- Backend: Java 21 y Spring Boot, con la versión de `backend/pom.xml`.
- Frontend: React y Vite, con las versiones de `frontend/package.json`.
- La figura ARQ-01 y el apartado 1.3 del diseño no son válidos en lo que contradiga lo anterior.
  No se añaden PostgreSQL, Redis, RabbitMQ ni OpenSearch.

## D-02 Comisión y cashback por tramos
Estado: PENDIENTE de validar por el equipo.
Afecta a RF-MON-03 y RF-PRE-01.

Cada porcentaje se aplica solo a la parte del precio que cae en su tramo.

| Parte del precio | Comisión | Cashback (solo Premium) |
|---|---|---|
| Hasta 100 € | 0 % | 0 % |
| De más de 100 € hasta 800 € | 3 % | 1 % |
| Más de 800 € | 5 % | 2 % |

Ejemplos (comisión / cashback): 80 € = 0 / 0; 400 € = 9 / 3; 1000 € = 31 / 11.

## D-03 Verificación del trabajador
Estado: PENDIENTE de validar por el equipo.
Afecta a CU-01 y SEQ-01.

El trabajador también verifica su correo con un código antes de que se active la cuenta,
además de superar la verificación del DNI.

## D-04 Contrato laboral
Estado: PENDIENTE de validar por el equipo.
Afecta a SEQ-03 y BD-01.

Se crea la tabla `CONTRATO_LABORAL` (empresa, profesional y ruta del PDF).
El campo `EMPRESA.contrato_empleado_pdf_url` no se usa, porque solo permite un contrato por empresa.

## D-05 Contraseña y código de verificación del cliente
Estado: VALIDADA (SCRUM-1).
Afecta a RF-AUT-02, RF-AUT-03 y CU-01.

- Contraseña de al menos 8 caracteres.
- Código de 6 dígitos enviado por correo, válido 10 minutos.
- 5 intentos. Al quinto fallo se anula el código.
- Al pedir un código nuevo se anula el anterior.

## D-06 Dónde se guarda el código
Estado: PENDIENTE de validar por el equipo.
Afecta a BD-01.

Tabla `CODIGO_VERIFICACION` vinculada a `USUARIO`: hash del código, caducidad e intentos.
