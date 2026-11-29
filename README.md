# PRACTICA Despliegue multitenant con Nginx

## La salida del comando nginx -t y ss -tlnp | grep :80 ejecutados dentro del contenedor daw.
![CAP1](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(8).png)
## Las peticiones curl -I -H "Host: ..." devolviendo 200 OK para ambos dominios.
![CAP2](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(12).png)
## Ambas webs cargadas en el navegador mostrando las URLs http://planes.daw y http://puertos.daw.
![CAP3](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(13).png)
![CAP4](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(14).png)
## El contenido de /var/log/nginx/access.log reflejando las peticiones exitosas y un error 404 probado deliberadamente.
![CAP5](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(18).png)
![CAP6](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(19).png)
![CAP7](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(20).png)
![CAP8](https://github.com/Ismail-wq2/Despliegue-multitenant-con-Nginx/blob/main/Imagenes%20NGINX/Imagen%20pegada%20(21).png)
