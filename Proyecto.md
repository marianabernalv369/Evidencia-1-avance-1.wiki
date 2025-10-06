# Proyecto

## Diagrama de flujo
_Inserta aquí la imagen del diagrama de flujo de la entrega 1 (adjúntala y enlázala)._

## Clases
### Main
- **Propósito:** Punto de entrada.
- **Métodos:** `main(String[] args)`; llama a `DbBootstrap.ensureDb()`.

### DbBootstrap
- **Propósito:** Validar y regenerar CSV en `db/`.
- **Atributos:** rutas a `doctores.csv`, `pacientes.csv`, `citas.csv`.
- **Métodos:** `ensureDb()`, `createIfMissing(file, lines)`.

### Cita (futura)
- **Atributos:** `id`, `idPaciente`, `idDoctor`, `fecha`, `hora`, `estado`, `nota`.
- **Métodos:** `confirmar()`, `reprogramar()`, `cancelar()`.
