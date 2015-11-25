# Problemas al migrar la base de datos

Durante la migración de datos, fui encontrandome con diferentes problemas. En numerosas ocaciones una migracioń crea un indice que, si luego falla, queda en la tabla.

Acá los enumero y sugiero el sql para arreglarlo:

## Registro_equipo apunta a equipo no existente

```sql
-- busco los registro con equipo extraviado
select * from registro_equipo where EQUIPO not in (select distinct id from equipos)
-- actualizo
update registro_equipo set equipo = 1 where id = 30921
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
select * from partediario where EQUIPO not in (select distinct id from equipos)
-- corrigo
update partediario set equipo = 1 where EQUIPO = 0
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
INSERT INTO `zweb`.`obras` (`CODIGO`, `OBRA`) VALUES ('BORRADA1', 'BORRADA');
INSERT INTO `zweb`.`obras` (`CODIGO`, `OBRA`) VALUES ('BORRADA2', 'BORRADA2');
-- cambiar los ID por los que corresponda
update partediario set OBRA = 64 where OBRA = 14;
update partediario set OBRA = 65 where OBRA = 24;
```

## Partes diarios con Operario eliminado
**NOTA: analizar que hacer con el equipo. Son muchas partes diarios sin utilizada.**
Para el desarrollo se creo un operario llamada "Desvinculado" y se pasaron los partes diarios a ese operario
```sql
-- creamos usuario receptor de todos los partes diarios extraviados
INSERT INTO `zweb`.`operarios` (`NOMBRE`) VALUES ('DESVINCULADO');
-- buscamos
select * from partediario where OPERARIO not in (select distinct id from operarios);
-- verificar que realmente no existe ningun operario con esos IDs
select * from operarios where id in (select distinct OPERARIO from partediario where OPERARIO not in (select distinct id from operarios))
-- actualizar NOTA: verificar que la cantidad actualizada coincide con la busqueda
update partediario set OPERARIO = 191 where OPERARIO not in (select distinct id from operarios)
```
