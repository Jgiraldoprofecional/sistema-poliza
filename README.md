# Sistema de Microservicios - Pólizas de Vehículos

## Descripción
Sistema de dos microservicios para validación de pólizas basado en historial de accidentes.

## Requisitos
- .NET 8.0 SDK
- Visual Studio Code
- SQLite

## Instalación

1. Clonar repositorio:
```bash
git clone https://github.com/TU_USUARIO/sistema-polizas.git
cd sistema-polizas
```

2. Restaurar paquetes:
```bash
dotnet restore
```

3. Ejecutar microservicios:

**Terminal 1:**
```bash
cd MicroservicioPolizas
dotnet run
```

**Terminal 2:**
```bash
cd MicroservicioValidaciones
dotnet run
```

## Endpoints

### Microservicio Pólizas (Puerto 5001)
- `GET /api/polizas/accidentes?placa={placa}`
- `POST /api/polizas/accidentes` Body: `{"placa": "abc123"}`

### Microservicio Validaciones (Puerto 5002)
- `POST /api/validaciones/consultar` Body: `{"placa": "abc123", "idCliente": "123"}`

## Pruebas
```bash
cd MicroservicioPolizas.Tests
dotnet test --collect:"XPlat Code Coverage"
```

## Autor
Luis Manuel Florez Hemao
Mateo Herera Murillo
Juan David Giraldo 
