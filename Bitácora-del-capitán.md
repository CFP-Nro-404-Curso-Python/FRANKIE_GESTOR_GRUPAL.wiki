Bitácora de cambios que van más allá de un commit


**27/09/2026. Alicia** modificó esquema.sql: En el bloque  SEMILLAS (Datos Iniciales Obligatorios) se modificó INSERT por INSERT OR IGNORE INTO (roles, usuarios y usuarios_roles. Resuelve el error de duplicado que proteje la integridad de los datos al ejecutar inicializar_bd() por segunda vez.

+