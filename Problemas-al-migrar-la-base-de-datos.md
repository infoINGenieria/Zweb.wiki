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

