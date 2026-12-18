# GymFit Manager · Evaluación Heurística y Rediseño de Usabilidad

## Introducción

La cadena de gimnasios GymFit usa en recepción una aplicación antigua con la que tienen muchos fallos y equivocaciones y algunos borran fichas sin querer. La intención de este documento es evaluar, rediseñarla y comprobar con usuarios sus cambios. 

## Evaluación Heurística

Escala de gravedad:
- No es problema **0**
- Estético **1**
- Menor **2**
- Grave **3**
- Catastrófico **4**

| # | Problema detectado | Dónde | Pauta que incumple | Gravedad (0-4) | Propuesta de mejora |
| --- | --- | --- | --- | --- | --- |
| 1 | El sexo se escribe a mano ('H', 'M' u 'O') | Formulario de alta | Control apropiado para minimizar la carga de memoria  | 3 | Sustituir por RadioButton excluyentes. |
| 2 | Mensaje de error muy técnico y con dobles negaciones  | Cuadro de diálogo de error | Mensajes claros, positivos y ayuda a recuperarse del error.  | 4 | Reescribirlo para que se lea de forma correcta indicando el posible error y cómo solucionarlo. |
| 3 | Barra de menús desordenada con nombres ambiguos y sin atajos | Barra de menús superior | Consistencia y estándares de plataforma | 3 | Reorganizar según el estándar y añadir los atajos en el taclado. |
| 4 | Ruta de guardado oculta tras 6 niveles de submenús | Menú / Barra inferior | Eficiencia de uso y accesibilidad de acciones fracuentes | 4 | Dar acceso directo a los botones principales en el formulario, barra de herramientas y atajos. |
| 5 | Menú contextual saturado con 16 opciones y 7 submenús en cascada | Clic derecho en tabla de socios | Diseño minimalista reduciendo las opciones sin ejecuatarlo con cascada | 3 | Reducir a 5 acciones frecuentes en un único nivel sin submenús en cascada. |
| 6 | Botón destructivo gigante en rojo brillante pegado al 'OK' y sin dialogo de confirmación | Zona inferior del formulario | Prevención de errores y separar los botones destructivos | 4 | Destacar la acción principal 'Guardar Socio', separar 'Borrar Formulario' y pedir confirmación del borrado de datos. |
| 7 | Fondo amarillo chillón, banner fucsia y tipografia informal con bajo constraste | Toda la pantalla | Estetica, constraste adecuado y tipogracia legible | 3 | Eliminarl banners distractores y aplicar una paleta armonica de 3-4 colores suabes con alto constrate. |
| 8 | Tipo de cuota usa casillas por lo que permite se puedan marcar varias cuotas a la vez | Formulario de alta | Control apropiado para selccionar unica  | 3 | Usar tarjetas con RadioButton agrupados en un ToggleGroup mostrando nombres y precios. |
| 9 | Provincia pide memorizar el codigo INE y fecha acepta dos formatos distintos ('dd/mm/aaaa o mm/dd/aa') | Formulario da alta | Recocimiento antes que recuerdo y prevencion de errores | 3 | Usar desplegables con nombres de provincias y selector de calendario.|
| 10 | Tabla de socios sin encabezados de columna, mezclado formatos de fecha y mostrando códigos numéricos sin leyendas | Panel derecho | Visibilidad del estado del sistema y claridad de datos. | 3 | Añadir titulo, encabezados claros y valores legibles. |

---

## Rediseño en JavaFX

He realizado todos los cambios dichos en la anterior tabla y aquí se puede ver el resultado

### Pantalla principal
![Pantalla principal.png](img/Pantalla%20principal.png)

### Pantalla principal con la tabla de socios
![Pantalla principal con tabla desplegada.png](img/Pantalla%20principal%20con%20tabla%20desplegada.png)

### Pantalla principal con mensaje de error
![Pantalla principal con el mensaje de error.png](img/Pantalla%20principal%20con%20el%20mensaje%20de%20error.png)

---

## Mini Test 

La tarea solicitada a los usuarios que tenemos que realizar para evaluar el éxito de la prueba:

"Da de alta a Laura Gómez Ruiz, nacida el 14/05/2003, de Sevilla, con cuota Joven y la clase de Spinning"

| Usuario | ¿Completada? | Tiempo | Errores o dudas | Satisfacción (1-5) |
| --- | --- | --- | --- | --- |
| **Usuario 1** | Si | 1:00s | Se equivocó con el IBAN | 4/5 |
| **Usuario 2** | Si | 45s | Se equivocó con su fecha y la volvio a hacer | 5/5 |

## Conclusiones y mejoras futuras

Tras ver las pruebas de los usuarios se ha comprobado que es más intuitiva que la anterior, al eliminar las dudas de la versión original, permitiendo completar el alta en menos de un minuto y sin errores críticos. 

Sin embargo, detecté que ambos tuvieron problemas con el IBAN al no estar seguros del formato ni llevar la cuenta de los dígitos. Como una mejora futura, haría una máscara de formato automático cada 4 caracteres al escribir el IBAN. 

---

# Tarea 11 · Distribución de la aplicación GymFit Manager

- **Autora:** Paula Rivas González 
- **Módulo:** Desarrollo de Interfaces 
- **Enlace de descarga del instalador:** https://github.com/Pau-rig/GymFitManager/releases/tag/v1.0.0
- **JAR firmado en el repositorio:** `dist/GymFitManager_signed.jar`

## 1. JAR ejecutable
El proyecto se exportó como JAR ejecutable desde IntelliJ IDEA creando una clase puente que se llama `Launcher` esta clase invoca a `HelloApplication.main(args)` para incluir correctamente el entorno de ejecución de JavaFX junto con los ficheros FXML y recursos.

## 2. Firma digital (JarSigner)
El paquete se firmó con `keytool` (para generar el almacén de claves propio) y `jarsigner` (para firmar el archivo y generar `dist/GymFitManager_signed.jar`). 

Por seguridad, ni el keystore (`.jks`) ni las contraseñas se han subido al repositorio.

### Conceptos de firma digital 
Para poder garantizar la autenticidad e integridad de la aplicación el proceso de firma se apoya en un keystore. Un `keystore` es un archivo cifrado normalmente con extensión `.jks` que funciona como un almacén seguro donde se guardan las claves privadas y los certificados digitales del desarrollador.

Un `keystore` puede contener varias entradas por eso se tienen que usar un alias para que pueda ser localizado y seleccionar el par de claves y certificado exacto con el que se va a firmar el paquete.

Una vez ejecutado jarsigner, dentro de la carpeta `META-INF/` del JAR se generan automáticamente dos ficheros: 
- El fichero .SF (Signature File): Este fichero almacena los resúmenes criptográficos (hashes) de cada archivo listado en el `MANIFEST.MF` para detectar cualquier modificación.
- El fichero .DSA: Este fichero contiene el bloque de firma digital del archivo .SF cifrado con la clave privada del autor junto con su certificado público, permitiendo que Java verifique que el paquete no ha sido alterado y que proviene realmente de quien dice ser.

![jar verified.png](img/jar%20verified.png)

## 3. Ejecutable EXE (Launch4j)
Para poder distribuir la aplicación en Windows como un ejecutable nativo, se utilizó `Launch4j` guardando su configuración en `build_exe/config.xml`. En la herramienta se indicó como archivo de salida `build_exe/GymFitManager.exe` y se vinculó al JAR firmado (dist/GymFitManager_signed.jar), añadiéndole además el icono personalizado `build_exe/icono.ico`.

En la pestaña **Header** se marcó el modo **GUI** para evitar que se abra una consola negra detrás de la ventana al arrancar el programa. En la pestaña **JRE** se estableció la versión mínima de Java en `21.0.0` para asegurar la compatibilidad sin exigir que el usuario tenga instalado un JDK completo. 

## 4. Asistente de instalación (Inno Setup)

Con Inno Setup (`build_exe/instalador.iss`) se compiló el instalador `Setup_GymFitManager.exe`, empaquetando el ejecutable y el JAR firmado. El asistente instala la aplicación por defecto en **Program Files**, permite al usuario cambiar la ruta de instalación si lo prefiere, muestra el archivo de licencia (`build_exe/licencia.txt`), está configurado en español, muestra la barra de progreso durante la copia de archivos y ofrece la opción de ejecutar GymFit Manager al finalizar. 

## 5. Paquete Linux (.deb) y tabla de comandos

Para generar un paquete `.deb` en sistemas Debian o Ubuntu con `checkinstall`, se prepara un script de instalación que copie el JAR a `/opt/gymfit-manager/`, cree un lanzador ejecutable en `/usr/local/bin/gymfit-manager` y añada un acceso directo `.desktop` en `/usr/share/applications`. Una vez preparado, se ejecuta:

`sudo checkinstall -D --pkgname=gymfit-manager --pkgversion=1.0 --default`

| Comando | Acción | Efecto en el sistema | 
| --- | --- | --- |
| `sudo dpkg -i gymfit-manager_1.0_amd64.deb` | Instalar | Con este comando desempaqueta e instala los binarios, recursos y accesos directos del paquete `.deb` en el sistema. |
| `sudo apt-get remove gymfit-manager` | Desinstalar | Este comando elimina el programa y sus ejecutables, pero conserva los archivos de configuración por si se vuelve a instalar. |
| `sudo apt-get clean` | Limpiar caché | Con este comando borra los instaladores de `.deb` guardados en la caché local (`/var/cache/apt/archives/`) para liberar espacio en disco pero no es capaz de desinstalar el programa. |
| `sudo apt-get purge gymfit-manager` | Purgar | Este comando desinstala completamente el programa y elimina completamente todos los archivos de configuración que pueden quedar residualmente. |

## 6. Distribución y prueba en equipo limpio

El instalador `Setup_GymFitManager.exe` se subió a **GitHub Releases** y se probó su funcionamiento completo (instalación, arranque y desinstalación):

1. Asistente de instalación (licencia y elección de ruta):
![Licencia.png](img/Licencia.png)
![ruta.png](img/ruta.png)
2. Progreso y finalización:
![progreso.png](img/progreso.png)
![finalización.png](img/finalizaci%C3%B3n.png)
3. Aplicación instalada y en ejecución:
![app_ejecutada.png](img/app_ejecutada.png)
4. Desinstalación de la aplicación:
![desinstalacion.png](img/desinstalacion.png)

## Uso de IA

La IA en este proyecto lo he utilizado como un apoyo para resolver dudas puntuales a la hora de realizar la configuración y utilización de Launch4j e Inno Setup, y la sintaxis en la redacción del `README.md`.