# PRACTICA Despliegue multitenant con Nginx

## La salida del comando nginx -t y ss -tlnp | grep :80 ejecutados dentro del contenedor daw.
![CAP1](ruta_de_la_imagen)
## Las peticiones curl -I -H "Host: ..." devolviendo 200 OK para ambos dominios.

## Ambas webs cargadas en el navegador mostrando las URLs http://planes.daw y http://puertos.daw.

## El contenido de /var/log/nginx/access.log reflejando las peticiones exitosas y un error 404 probado deliberadamente.
