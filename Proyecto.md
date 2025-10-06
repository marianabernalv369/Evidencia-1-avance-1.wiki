# Proyecto

## Diagrama de flujo
(Inserta aquí la imagen del diagrama de flujo de la entrega 1).

## Clases
### Main
- Propósito: punto de entrada; llama a `DbBootstrap.ensureDb()`.

### DbBootstrap
- Propósito: validar/regenerar CSV en `db/`.
- Atributos: rutas a `doctores.csv`, `pacientes.csv`, `citas.csv`.
- Métodos: `ensureDb()`, `createIfMissing(...)`.

### Cita (futura)
- Atributos: `id`, `idPaciente`, `idDoctor`, `fecha`, `hora`, `estado`, `nota`.
- Métodos: `confirmar()`, `reprogramar()`, `cancelar()`.
