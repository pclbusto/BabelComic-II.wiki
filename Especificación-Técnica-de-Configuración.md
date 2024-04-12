# Especificación Técnica de Configuración

## Diagrama Esquema de configuración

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

## setups
Contiene la configuracion mas general. Guarda info de la UI para poder mantener cierta memoria. Esta tabla solo debería tener un registro. 


| Campo                    | tipo       | Descripción|
| --------                 | -------    | ------|
| setupkey                 | integer    |identificador unico del registro.|
| directorioBase           | string     |Path que le permite al sistema establecer el path para el resto de los directorios. Debería ser la raíz donde se encuentra BabelComics. Pero en path absoluto no relativo. Por ejemplo donde estan las imagenes de los covers o los icones de la app.|
| cantidadComicsPorPagina  | integer    |Cantidad de covers que se pueden mostrar en la pagina principal del sistema. A mayor cantidad por páginas la performance se puede degradar porque el proceso que crea los thumnails va a necesitar mas tiempo para generar lo de una pagina.|
| ultimoVolumeIdUtilizado  | string     |identificador unico del registro.|
| anchoArbol               | integer    |identificador unico del registro.|
| expresionRegularNumero   | string     |identificador unico del registro.|
| anchoThumnail            | integer    |identificador unico del registro.|


## setup_vineKeys_status
## setup_tipos_archivo
## setup_directorios