# Migración de base de datos

Es necesario realizar modificaciones en la base de datos sin perder los datos del sistema.

Para ello, es necesario aplicar las migraciones desde django.

Pasos:

1. Comentar apps de zweb en settings.
2. Correr migraciones de otras apps.
3. Descomentar apps de zweb.
4. Ejecutar la primera migración **0001** de cada app con el parámetro `--fake`, en este orden:
  * Parametros
  * Registro
  * Core
  * Indumentaria
  * Documento
5. Ejecutar las migraciones restantes.