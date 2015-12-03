# Script completo de migración
## No aplicar directamente

```sql
select * from alarma where RI_ID not in (select RIID from ri);

update alarma set RI_ID = null where RI_ID not in (select RIID from ri);

select * from combustible where ESTACIONID not in (select id from est_servicio);
--Insertar esta estación igualmente, ya que luego de algunas migración si hay datos para el select de arriba
INSERT INTO est_servicio (ID, NOMBRE) VALUES (1, 'default');

select * from registro_equipo where EQUIPO not in (select distinct id from equipos);

update registro_equipo set equipo = 1 where id = 30921;

select * from registro_equipo where IDSERVICIO not in (select distinct id from est_servicio);

update registro_equipo set IDSERVICIO = null where IDSERVICIO = 0;

select * from partediario where EQUIPO not in (select distinct id from registro_equipo);

update partediario set equipo = null where equipo = 0;

select * from partediario where FUNCION not in (select distinct id from funcion);

update partediario set FUNCION = 1 where FUNCION = 0;

select * from partediario where OBRA not in (select distinct id from obras);

INSERT INTO obras (`CODIGO`, `OBRA`) VALUES ('BORRADA1', 'BORRADA');
INSERT INTO obras (`CODIGO`, `OBRA`) VALUES ('BORRADA2', 'BORRADA2');

update partediario set OBRA = 64 where OBRA = 14;
update partediario set OBRA = 65 where OBRA = 24;

select * from partediario where OPERARIO not in (select distinct id from operarios);

INSERT INTO operarios (`NOMBRE`, `FUNCION`, `DESARRAIGO`) VALUES ('DESVINCULADO', 1, 0);

select * from operarios where id in (
  select distinct OPERARIO from partediario where OPERARIO not in (select distinct id from operarios));

update partediario set OPERARIO = 195 where OPERARIO not in (select distinct id from operarios);


delete from epp_entrega_item;
delete from epp_entrega;

select * from informes_horas where id_operario not in (select distinct id from operarios);

update informes_horas set ID_OPERARIO = 195 where ID_OPERARIO not in (select distinct id from operarios);

select * from ri where OBRAID not in (select id from obras);

update ri set OBRAID = null where OBRAID not in (select id from obras);
```