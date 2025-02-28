# Volumens Manager

Entidad que administra: Volumen

## Constructores

* Volumens ()

## Métodos

### get_comicbook_info_by_volume
### get_comicbook_info_status 
### get_volume_status
### get_cantidad_comics_asociados_al_volumen
### get_cantidad_comics_asociados_a_volumenes
### new_record
### normalizar_comics_vinculados

Chequea si existe una carpeta con el nombre del Volumen, de no existir la crea. Luego copia todo los comics asociados a este *Volumen* a la carpeta previamente creada. Los comics que copia se les cambia el nombre por uno bajo la siguiente estructura <VOLUMEN>-<AÑO INCIO>-<NRO>-<NRO COPIA>.<EXTENSION ORIGINAL DEL ARCHIVO>. Por cada Archivo copiado crea una entreda en la base de datos con el nuevo archivo y le asocia la *Informacion del Comic* que le corresponda. La estructura del nombre solo es opcional la parte de <NRO COPIA>, esto solo se usa en caso que se tenga el archivo duplicado pero en distintas carpetas, para evitar error por archivo duplicado se arma una secuencia para el mismo archivo. Se chequea si tiene configuración de paginas y de ser asi las copia tambien. Los archivos originales son enviados a la papelera.



Busca todo los comics asociados a este Volumen. y



