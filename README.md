# SansaWeigh

Microservicio REST para registrar y controlar el pesaje de paquetes ("cajas misteriosas") con reglas de negocio estrictas, tolerancia a fallos de red y documentación completa. Proyecto de equipo del Taller de Herramientas de Desarrollo (USM).

![Java](https://img.shields.io/badge/Java-25-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F) ![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248) ![Redis](https://img.shields.io/badge/Redis-7-DC382D) ![OpenAPI](https://img.shields.io/badge/OpenAPI-3-85EA2D)

## Qué hace

- Registra pesajes (`POST /api/pesajes`) y avanza su estado (`PATCH /api/pesajes/{id}`).
- Clasifica cada paquete en **liviano, mediano o pesado** y convierte Sansas a kilos (1 Sansa = 1,337 kg).
- Aplica reglas de negocio: los paquetes pesados no pueden ingresar entre las 20:00 y las 06:00, y una balanza con ID primo no procesa pesados en días impares.
- Controla el ciclo de vida con una máquina de estados (`INGRESADO → PESADO → APROBADO/RECHAZADO → DESPACHADO`) y rechaza transiciones inválidas.
- Consulta una API externa de balanzas con reintentos (hasta 3, con *backoff* exponencial). Si falla, usa la última respuesta guardada en Redis y, si no existe, un valor por defecto.

## Stack y decisiones técnicas

| Área | Tecnología |
|---|---|
| Lenguaje y framework | Java 25, Spring Boot 4.1 |
| Persistencia | MongoDB 7 (Spring Data) |
| Caché y resiliencia | Redis 7, `@Retryable` y `@Recover` |
| Cliente HTTP | `RestClient` |
| Documentación de la API | springdoc, OpenAPI 3 (`docs/openapi.yaml`) y Swagger UI |
| Entorno local | Docker Compose (MongoDB, Redis y una API externa simulada) |
| Documentación del proyecto | Docsify (carpeta `docs/`) |
| Arquitectura | Capas: controllers, services, client, repositories, utils |

## Cómo ejecutarlo

Requisitos: Java 25 y Docker.

```bash
docker compose up -d                                   # MongoDB, Redis y API simulada
SPRING_PROFILES_ACTIVE=local ./mvnw spring-boot:run    # app en http://localhost:8080
```

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Especificación OpenAPI: `http://localhost:8080/api-docs`

Las credenciales de `docker-compose.yml` son solo para desarrollo local.

### Ejemplo

```bash
curl -X POST http://localhost:8080/api/pesajes \
  -H "Content-Type: application/json" \
  -d '{"idBalanza": "7", "idPaquete": "PKG-001", "pesoEnSansas": 12.5}'
```

Respuestas: `201` creado, `400` datos inválidos o transición de estado no permitida, `409` regla de negocio incumplida.

## Pruebas

```bash
./mvnw test
```

## Documentación

Arquitectura, reglas de negocio, manual de usuario y problemas conocidos están en [`docs/`](docs/). Para verla como sitio:

```bash
npx docsify-cli serve docs
```

## Equipo

- Felipe Bravo
- Eduardo Jones
- Vicente Paredes
