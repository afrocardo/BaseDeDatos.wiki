* INSERT: Inserta valores en la tabla.
insert into Municipio values(1,'Merida','Badajoz',NULL)

* UPDATE: Modifica valores en la tabla.
update municipio set provincia='Caceres' from municipio,vivienda where direccion='Anas' and municipio.id_municipio=vivienda.id_patata
* DELETE: Borra valores en la tabla.
 delete propietario --Borra toda las filas de la tabla,ya que no lleva from.
--o
delete vivienda from municipio,vivienda where denominacion='MERIDA' and municipio.id_municipio=vivienda.id_patata
* SELECT: Muestra valores de una tabla.
select * from Municipio 
