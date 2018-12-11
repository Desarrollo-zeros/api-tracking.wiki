Bueno aca, tratare de explicar que hice.
 1. Primero, descargue el instalador de Laravel usando Compose `composer global require laravel/installer`
 2. Creo el proyecto con composer global `composer create-project --prefer-dist laravel/laravel api-traking`
 3. voy a la carpeta donde se creo el proyecto y hago un update `composer update` esto actualizara todos los archivos a la version de php que usas 
# Comenzemos. 

**Librerias** 

1.JWT como instalar? -> `https://blog.pusher.com/laravel-jwt/` leamos un poco

2.geoip2 como instalar? -> `http://lyften.com/projects/laravel-geoip/doc/` 

***
APis
***

- actualizarPersona: "http://tracking-api.cf:8000/api/users/actualizarPersona" -> requiere token
- estado: "http://tracking-api.cf:8000/api/users/estado" -> busca token -> Metodo["GET"]
- guardarPersona: "http://tracking-api.cf:8000/api/users/guardarPersona" -> requiere token -> Metodo["POST"]
- iniciar: "http://tracking-api.cf:8000/api/users/iniciar" -> crea token -> Metodo["POST"]
- map: "http://tracking-api.cf:8000/map" no api -> Metodo["GET"]
- panel: "http://tracking-api.cf:8000/panel" no api -> -> Metodo["GET"]
- persona: "http://tracking-api.cf:8000/api/users/persona" -> requiere token -> Metodo["GET"]
- registrar: "http://tracking-api.cf:8000/api/users/registrar"  -> requiere token -> Metodo["POST"]
- ubicaciones: "http://tracking-api.cf:8000/api/users/ubicaciones"  -> registro sin toekn -> -> Metodo["GET"]
- verGps: "http://tracking-api.cf:8000/api/users/verGps"  -> requiere token -> -> Metodo["GET"]


Route api `

- Route::post('users/iniciar', 'UsuarioControllers@iniciar'); //no requiere token
- Route::post('users/registrar', 'UsuarioControllers@registrar'); //no requiere token

- Route::get('users/ubicaciones',function (){return response()->json(\Illuminate\Support\Facades\DB::table("ubicaciones")->get()); //no requiere token});

- Route::group(['middleware' => ['jwt.verify']], function() { //requiere toekn`
    - Route::get('users/estado', 'UsuarioControllers@estado');
    - Route::get('users/persona','PersonaControllers@ver');
    - Route::post('users/guardarPersona','PersonaControllers@registrar');
    - Route::post('users/actualizarPersona','PersonaControllers@actualizar');
    - Route::get('users/verGps',"UbicacionControllers@ver");
- });
`

Header 
` "Content-Type": "application/json; charset=utf-8",
  "Authorizations" : "Bearer token"`


Rest api registrar, registra el usuario
- `http://tracking-api.cf:8000/api/users/registrar`-

        $usuario["registrar"] = [
             'username' => 'required|string|max:255|unique:usuarios',
             'email' => 'required|string|email|max:255|unique:usuarios',
             'password' => 'required'
         ];
 
- POST registrar -
- <img> -- <img>

Rest api Iniciar, este funciona para la creacion de token y validacion del sistema 
- `http://tracking-api.cf:8000/api/users/iniciar`-

        $usuario["iniciar"] = [
             'username' => 'required',
             'password' => 'required'
        ];

- POST Iniciar-
- <img> -- <img>

Rest api estado, esta funcion devuelve un token y datos del usuario
- `http://tracking-api.cf:8000/api/users/estado`-
- GET estado
- <img> -- <img>

Rest api Persona, esta funcion devuelve los datos personales de la persona
- `http://tracking-api.cf:8000/api/users/persona`-
- GET persona
- <img> -- <img>





