**Terminal mostrando los logs**
<img width="1451" height="497" alt="image" src="https://github.com/user-attachments/assets/d11968d1-32e2-4e4d-afcc-c487f1780739" />


**Carpeta output con el archivo transformado**
<img width="856" height="285" alt="image" src="https://github.com/user-attachments/assets/fbcbb2d7-3214-4c8d-9d07-9c30a2ec0133" />

<img width="1199" height="228" alt="image" src="https://github.com/user-attachments/assets/2b42c778-8778-4d01-ba9c-2dd0eb7915d7" />


**Respuestas a las preguntas de reflexión**

1. ¿Qué representa el patrón "File Transfer"?
El patrón File Transfer es un Enterprise Integration Pattern (EIP) fundamental que usa el sistema de archivos como un canal confiable para mover datos de un sistema a otro, siendo ideal para la ingesta de información.

2. ¿Qué limitaciones tiene este enfoque?
Su principal limitación es el acoplamiento, ya que requiere que la aplicación tenga acceso físico al sistema de archivos de origen y carece de un manejo robusto de transacciones distribuidas.

3. ¿En qué escenarios reales sería útil?
Es útil principalmente para integrar sistemas heredados (legacy) o aplicaciones de terceros que solo pueden exportar o consumir datos mediante la generación o lectura de archivos en un directorio.
