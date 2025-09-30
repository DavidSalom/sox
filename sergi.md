# PARTE 1

```js
ls /home/david/
pwd
cd /home/david/projectes/projecte1
cp /home/david/projectes/projecte1/index.html /home/david/projectes/projecte2
rm /home/david/projectes/projecte1/script.js
mv /home/david/projectes/projecte2/readme.md /home/david/projectes/projecte3
cat /home/david/documentacio/informe.txt
man cd
grep "error" /home/david/servidor.log
more /home/david/servidor.log
tail -n10 /home/david/servidor.log
find /home/david/ -name "*.txt" -type f
wc /home/david/projectes/projecte3/noticies.txt
ls > /home/david/directori0ut.txt
echo "Nuevo cambio realizado" >> /home/david/servidor.log


```

# PARTE 2

```js
mkdir -p /home/david/projectes/projecte4
mkdir -p /home/david/documentacio/backup
echo "Contenido generado por el script" > /home/david/projectes/projecte4/nota.txt
echo "Nuevo código generado para el proyecto" > /home/david/projectes/projecte4/codigo.py
echo "Error fatal: archivo no encontrado" > /home/david/logs/error.log
echo "Servidor funcionando correctamente" >> /home/david/logs/servidor.log
echo "Actualizando contenido de archivos existentes..."
echo "Este es un informe actualizado sobre el proyecto." > /home/david/documentacio/informe.txt
echo "Versión 2.0 de la documentación del proyecto" > /home/david/documentacio/manual.pdf
mv /home/david/projectes/projecte2/code.py /home/david/projectes/projecte3/
mv /home/david/projectes/projecte3/noticies.txt /home/david/projectes/projecte3/noticias_actualizadas.txt
cp /home/david/projectes/projecte4/codigo.py /home/david/projectes/projecte2/
rm /home/david/projectes/projecte1/script.js
echo "Nuevo log generado por el script." >> /home/david/logs/servidor.log
touch /home/david/projectes/projecte4/archivo_vacio.txt

```
# PARTE3

```js
Listar estructura completa
tree /home/david
mkdir -p /home/david/projectes/projecte4
echo "Bienvenido al Proyecto 4" > /home/david/projectes/projecte4/readme.md
find /home/david/projectes/ -name "*.py"
cat /home/david/projectes/projecte4/nota.txt
tail /home/david/projectes/projecte4/codigo.py
ls /home/david/projectes/projecte2/code.py
ls /home/david/projectes/projecte3/code.py
find /home/david/projectes/ -name "*.txt"
cat /home/david/documentacio/informe.txt
pdftotext /home/david/documentacio/manual.pdf -
echo "Verificado por el alumno" >> /home/david/logs/servidor.log
grep script /home/david/logs/error.log
mkdir -p /home/david/documentacio/backup
cp /home/david/logs/servidor.log /home/david/documentacio/backup/
mv /home/david/projectes/projecte4/archivo_vacio.txt /home/david/projectes/projecte4/sin_contenido.txt
ls /home/david/logs/*.log | wc -l

cd /home/david/projectes/
tar -czf projecte4.tar.gz projecte4/
```