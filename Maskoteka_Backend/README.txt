# Maskoteka – Backend AWS

Repositorio organizado de las funciones Lambda del backend de Maskoteka.

## Arquitectura

Android (Jetpack Compose) → Amazon API Gateway → AWS Lambda → Amazon DynamoDB

## Estructura

```text
Maskoteka_Backend/
├── README.md
└── lambdas/
    ├── usuarios/
    ├── mascotas/
    ├── servicios/
    ├── disponibilidad/
    ├── citas/
    └── pagos/
```

## Inventario de funciones

### Usuarios (6)
| Archivo | Función |
|---|---|
| `funUsuarioRegistrar.py` | Registrar un usuario |
| `funUsuarioListar.py` | Listar usuarios |
| `funUsuarioObtener.py` | Obtener un usuario por ID |
| `funUsuarioLogin.py` | Validar inicio de sesión |
| `funUsuarioActualizar.py` | Actualizar datos de un usuario |
| `funUsuarioEliminar.py` | Eliminar un usuario |

### Mascotas (5)
| Archivo | Función |
|---|---|
| `funMascotaRegistrar.py` | Registrar una mascota |
| `funMascotaListar.py` | Listar mascotas |
| `funMascotaObtener.py` | Obtener una mascota por ID |
| `funMascotaActualizar.py` | Actualizar datos de una mascota |
| `funMascotaEliminar.py` | Eliminar una mascota |

### Servicios (2)
| Archivo | Función |
|---|---|
| `funServicioListar.py` | Listar servicios |
| `funServicioObtener.py` | Obtener un servicio por ID |

### Disponibilidad (2)
| Archivo | Función |
|---|---|
| `funDisponibilidadListar.py` | Listar disponibilidad |
| `funDisponibilidadObtener.py` | Obtener disponibilidad por ID |

### Citas (5)
| Archivo | Función |
|---|---|
| `funCitaRegistrar.py` | Registrar una cita |
| `funCitaListar.py` | Listar citas |
| `funCitaObtener.py` | Obtener una cita por ID |
| `funCitaCancelar.py` | Cancelar una cita |
| `funCitaReprogramar.py` | Reprogramar una cita |

### Pagos (3)
| Archivo | Función |
|---|---|
| `funPagoRegistrar.py` | Registrar un pago |
| `funPagoListar.py` | Listar pagos |
| `funPagoObtener.py` | Obtener un pago por ID |

**Total: 23 funciones Lambda.**

## Tablas DynamoDB identificadas en el código

- `usuarios`
- `mascotas`
- `servicios`
- `disponibilidad`
- `citas`
- `pagos`

## Configuración de despliegue

Los archivos conservan el nombre de entrada `lambda_handler`. Al configurar cada función en AWS Lambda, verifica que el handler corresponda al nombre del archivo, por ejemplo:

`funPagoRegistrar.lambda_handler`

La integración con API Gateway (rutas, métodos HTTP, parámetros y permisos) debe documentarse a partir de la configuración real del API. No se inventan aquí rutas ni métodos que no aparecen confirmados en el código fuente.

## Consideraciones

- El código de las funciones se separó en archivos individuales sin modificar intencionalmente su lógica.
- `boto3` está disponible en el entorno de ejecución de AWS Lambda para Python.
- No incluir credenciales, claves de acceso, tokens ni contraseñas en el repositorio.
- Antes de desplegar, probar cada función con su evento correspondiente y verificar permisos IAM y variables de entorno.
