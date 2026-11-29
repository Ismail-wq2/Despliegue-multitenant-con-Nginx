# PRACTICA Despliegue multitenant con Nginx

## La salida del comando nginx -t y ss -tlnp | grep :80 ejecutados dentro del contenedor daw.
![CAP1](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(8).png)
## Las peticiones curl -I -H "Host: ..." devolviendo 200 OK para ambos dominios.

## Ambas webs cargadas en el navegador mostrando las URLs http://planes.daw y http://puertos.daw.

## El contenido de /var/log/nginx/access.log reflejando las peticiones exitosas y un error 404 probado deliberadamente.
