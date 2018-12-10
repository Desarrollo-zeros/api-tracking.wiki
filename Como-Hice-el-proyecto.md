Bueno aca, tratare de explicar que hice.
 1. Primero, descargue el instalador de Laravel usando Compose `composer global require laravel/installer`
 2. Creo el proyecto con composer global `composer create-project --prefer-dist laravel/laravel api-traking`
 3. voy a la carpeta donde se creo el proyecto y hago un update `composer update` esto actualizara todos los archivos a la version de php que usas 
# Comenzemos. 

**Librerias** 

1.JWT como instalar? -> `https://blog.pusher.com/laravel-jwt/` leamos un poco

2.geoip2 como instalar? -> `http://lyften.com/projects/laravel-geoip/doc/` 

{
	"api":{
		"actualizarPersona": "url/api/users/actualizarPersona"
		"estado": "url/api/users/estado"
		"guardarPersona": "url/api/users/guardarPersona"
		"iniciar": "url/api/users/iniciar"
		"map": "url/map" 
		"panel": "url/panel"
		"persona": "url/api/users/persona"
		"registrar": "url/api/users/registrar"
		"ubicaciones": "[object Storage]api/users/ubicaciones"
		"verGps": "url/api/users/verGps"
	}
}
