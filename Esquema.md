# Esquemas de tablas

## Esquema de configuración

```mermaid
  erDiagram
setup_directorios{
	string pathDirectorio	PK
}

setup_tipos_archivo {
	string tipoArchivo PK
}

setup_vineKeys{
	string key PK
}

setup_vineKeys_status{
	string key PK,FK
	string recursoId PK
	integer cantidadConsultas
	integer fechaHoraInicioConsulta
}

setups {
	integer setupkey PK
	string directorioBase	
	integer cantidadComicsPorPagina	
	string ultimoVolumeIdUtilizado	
	integer anchoArbol	
	string expresionRegularNumero	
	integer anchoThumnail	
}
```
Para ver en mas detalle las tablas especificación técnica de configuración

```mermaid
  erDiagram
      volumens }o--|| publishers : "es editado por"
      volumens{
               integer id_volume PK
               string nombre
               string deck
               string descripcion
               string url
               string image_url
               string id_publisher FK "Deberìa ser entero pero esta como string"
               string publisher_name
               integer anio_inicio
               integer cantidad_numeros
      }
publishers{
 integer id_publisher PK
		string name
		string deck
		string description
		string logoImagePath
		string localLogoImagePath
		string siteDetailUrl
}
comicbooks ||--|| comicbooks_info : "obtiene info de" 

comicbooks{
	string	path
	integer	id_comicbook PK
	string	id_comicbook_info
	integer	calidad
	integer	en_papelera
}

comicbooks_info }|..|| volumens : "pertenece a (id_volume)"
comicbooks_info {
integer id_comicbook_info PK
string titulo	
integer id_volume
string nombre_volumen	
string numero	
integer fecha_tapa
string resumen	
string nota	
float rating
string api_detail_url	
string url	
float orden
boolean actualizado_externamente  "Se verifica que sea un valor entre 0 y 1"
}

comicbooks_info }|..|| comicbooks_info_cover_url : "tiene (id_comicbook_info)"

comicbooks_info_cover_url {
 integer id_comicbook_info PK "restrincción que exista el id_comicbook_info en la tabla comicbook_info"
 string thumb_url PK
}
comicbooks_info }o..|{ arcos_argumentales_comics_reference: " (id_comicbook_info)"
arcos_argumentales }o..|{ arcos_argumentales_comics_reference: " (id_arco_argumental)"

arcos_argumentales_comics_reference{
	integer id_comicbook_info FK "REFERENCES comicbooks_info(id_comicbook_info"
	integer id_arco_argumental FK "REFERENCES arcos_argumentales(id_arco_argumental)"	
	integer orden
}


arcos_argumentales  {
	integer id_arco_argumental PK
	string nombre
	string deck
	string descripcion
	integer ultimaFechaActualizacion
	integer cantidad_comicbooks
}

comicbooks }o..|{ comicbooks_detail: "detalla (comicbook_id)"

comicbooks_detail {
	integer comicbook_id FK
	integer indicePagina PK
	integer ordenPagina
	integer tipoPagina
	string nombre_pagina
}

```

