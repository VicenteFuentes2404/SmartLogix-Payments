<<<<<<< HEAD
# SmartLogix-Payments
Microservicio encargado de pagos para el proyecto SmartLogix.
=======
# Payments MS

Microservicio de pagos simulados, estados de pago y compensacion `refund-pending`.

## Ejecutar

```powershell
mvn spring-boot:run
```

Puerto: `8084`

## Pruebas y cobertura

```powershell
mvn test
mvn jacoco:report
mvn clean verify
```

Reporte JaCoCo:

```text
target/site/jacoco/index.html
```

Cobertura verificada: `79,49%`.

## Swagger

```text
http://localhost:8084/swagger-ui.html
http://localhost:8084/v3/api-docs
```

## DTOs principales

- `PaymentRequestDTO`
- `PaymentResponseDTO`

Los tests cubren pago aprobado, rechazado, busqueda por ID, pagos por orden y marca de reembolso pendiente.
>>>>>>> daa4498 (Inicializando repositorio)
