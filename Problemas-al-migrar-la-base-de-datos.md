# Problemas al migrar la base de datos

Durante la migración de datos, fui encontrandome con diferentes problemas. En numerosas ocaciones una migracioń crea un indice que, si luego falla, queda en la tabla. (eliminarlo antes de intentar nuevamnete la migración)

Antes de migrar cada App, verificar los errores que encontré!

Acá los enumero y sugiero el sql para arreglarlo:

# Registro

## Alarma apuntando a RI inexistente
```sql
select * from alarma where RI_ID not in (select RIID from ri)
update alarma set RI_ID = null where RI_ID not in (select RIID from ri);
```

## Combustible apunta a estacion de servicio borrada
```sql 
-- buscar cuales quedaron huerfanas
select * from combustible where ESTACIONID not in (select id from est_servicio);
-- Si quedaron apuntando a 1, creo una estación con ID 1
INSERT INTO est_servicio (ID, NOMBRE) VALUES (1, 'default');
```

## Registro_equipo apunta a equipo no existente

```sql
-- busco los registro con equipo extraviado
select * from registro_equipo where EQUIPO not in (select distinct id from equipos);
-- actualizo
update registro_equipo set equipo = 1 where id = 30921;
```

## Registro_equipo apunta a estacio_servicio inexistente
```sql
-- busco
select * from registro_equipo where IDSERVICIO not in (select distinct id from est_servicio)
-- hago null los extraviados , por lo general 0
update registro_equipo set IDSERVICIO = null where IDSERVICIO = 0
```

## Partediario apuntando a equipo inexistente
```sql
-- busco, normalmente 0
select * from partediario where EQUIPO not in (select distinct id from registro_equipo)
-- corrigo
update partediario set equipo = null where equipo = 0
-- o algo así

update partediario set equipo = null where id in (
	select distinct id from partediario where EQUIPO not in (select distinct id from registro_equipo)
)
```

## Partediario apuntando a funcion inexistente
```sql
select * from partediario where FUNCION not in (select distinct id from funcion)
update partediario set FUNCION = 1 where FUNCION = 0
```

## Partediario apuntado a obras borradas
Nota: en este caso, comviene ver cuantas obras se borrar y crear nuevas para hacer referencia a ellas
```sql
select * from partediario where OBRA not in (select distinct id from obras)
-- me tiro dos obras borradas, 14 y 24
INSERT INTO obras (`CODIGO`, `OBRA`) VALUES ('BORRADA1', 'BORRADA');
INSERT INTO obras (`CODIGO`, `OBRA`) VALUES ('BORRADA2', 'BORRADA2');
-- cambiar los ID por los que corresponda
update partediario set OBRA = 64 where OBRA = 14;
update partediario set OBRA = 65 where OBRA = 24;
```

## Partes diarios con Operario eliminado
**NOTA: analizar que hacer con el equipo. Son muchas partes diarios sin utilizada.**
Para el desarrollo se creo un operario llamada "Desvinculado" y se pasaron los partes diarios a ese operario
```sql
-- creamos usuario receptor de todos los partes diarios extraviados
INSERT INTO operarios (`NOMBRE`, `FUNCION`, `DESARRAIGO`) VALUES ('DESVINCULADO', 1, 0);
-- buscamos
select * from partediario where OPERARIO not in (select distinct id from operarios);
-- verificar que realmente no existe ningun operario con esos IDs
select * from operarios where id in (select distinct OPERARIO from partediario where OPERARIO not in (select distinct id from operarios))
-- actualizar NOTA: verificar que la cantidad actualizada coincide con la busqueda
update partediario set OPERARIO = 195 where OPERARIO not in (select distinct id from operarios)
```

# Indumentaria

## EppEntrega con Operario inexistente
```sql
-- Elinar registros. No se ha utilizado aún.
delete from epp_entrega_item; 
delete from epp_entrega;
```

# Documento

## InformesHoras con Operario extraviado
```sql
-- Similar a partediario. Pongo los informes relacionados con el usuario Desvinculado
-- Busco
select * from informes_horas where id_operario not in (select distinct id from operarios);
-- Corrijo
update informes_horas set ID_OPERARIO = 191 where ID_OPERARIO not in (select distinct id from operarios)
```

## RI apuntando a Obra inexistente
```sql 
select * from ri where OBRAID not in (select id from obras);
update ri set OBRAID = null where OBRAID not in (select id from obras);
```