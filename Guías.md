# Guías

## Ejecutar JAR
java -jar out/artifacts/*/*.jar

## Flujo de ramas
- feature/<nombre> → develop (merge --no-ff, sin borrar).
- develop → master para releases.
- Tags: v1.0, v1.0.1, …

## Carpeta db/
- `db/` no sube datos (tiene `.gitignore`).
- La app crea CSV por defecto si faltan.
