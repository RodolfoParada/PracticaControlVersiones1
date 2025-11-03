##Comandos Esenciales de Git
### git status:
**Sirve para visualizar los archivos modificados y creados. Permite elegir qué archivos o si todos serán agregados para el próximo commit.

### git add .
Agrega todos los archivos modificados/creados al staging area

### git commit -m"mensaje descriptivo"
**Crea el commit con un mensaje

### git push: 
**Sube los commits al repositorio remoto

### git diff: 
**Sirve para visualizar los cambios en los archivos antes de que sean agregados al staging area con git add .

### git log:  
**Permite ver el historial de los commits subidos en el repositorio.


### Función corregida
```
function saludar(nombre) {
  console.log(`Hola, ${nombre}!`);
}
```
```
saludar('Desarrollador'); // Output en consola: Hola, Desarrollador!
```

### Incorporación de Script en HTML
**Para observar el código anterior en la consola del navegador, debes agregar la siguiente línea antes de la etiqueta de cierre </body> en tu archivo index.html:

```
<script src="app.js"></script>
```