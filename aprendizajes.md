A) ¿Qué es Git y para qué sirve?
Git es un sistema de control de versiones distribuido que permite a los desarrolladores rastrear cambios en el código fuente durante el desarrollo de software. Su función principal es gestionar proyectos de forma colaborativa, permitiendo a múltiples personas trabajar en el mismo código sin conflictos y manteniendo un historial completo de todas las modificaciones.
 
B) Los 5 comandos que más vas a usar:
 
1.  git clone [URL] : Se usa para descargar una copia existente de un repositorio Git desde una ubicación remota (como GitHub) a tu máquina local.
​
2.  git add [archivo/directorio] : Prepara los cambios que has hecho en tus archivos, moviéndolos al "área de preparación" (staging area) para el próximo commit.
​
3.  git commit -m "Tu mensaje" : Guarda los cambios que están en el área de preparación en el historial de tu repositorio local, junto con un mensaje descriptivo.
​
4.  git push : Envía tus commits locales al repositorio remoto (por ejemplo, a GitHub), actualizando la versión compartida del proyecto.
​
5.  git pull : Descarga los últimos cambios del repositorio remoto a tu repositorio local, asegurando que tu copia esté al día con el trabajo de otros colaboradores.
 
C) Una duda que todavía tenés:
¿Cuál es la diferencia principal entre  git merge  y  git rebase  y en qué escenarios debería elegir uno sobre el otro?
La principal diferencia radica en cómo integran los cambios y cómo afectan el historial del proyecto:
 
-  git merge :
​
- ¿Cómo funciona? Crea un nuevo commit de fusión (merge commit) que tiene dos o más padres. Este commit es el que conecta las historias de las ramas que se están fusionando.
​
- Historial: Preserva el historial original de cada rama, mostrando explícitamente cuándo se fusionaron las ramas y de dónde provienen los cambios. El historial se ve como una red ramificada y con puntos de unión.
​
- Cuándo usarlo: Es la opción por defecto y más segura cuando quieres mantener un registro exacto de cuándo y cómo se integraron los cambios. Es ideal para integrar ramas de características (feature branches) de larga duración en la rama principal, o cuando estás trabajando en un equipo donde es crucial ver un historial no modificado. También es preferible si ya has compartido tu rama públicamente, ya que reescribir un historial compartido puede causar problemas a otros colaboradores.
​
-  git rebase :
​
- ¿Cómo funciona? Reescritura el historial de una rama. Toma los commits de tu rama y los "aplica" uno a uno sobre la punta de la rama base (por ejemplo,  master ). Esto crea nuevos commits con nuevos hashes, haciendo que parezca que tu rama comenzó desde el punto más reciente de la rama base.
​
- Historial: Resulta en un historial de proyecto lineal y más "limpio", sin los commits de fusión. Se ve como si todo el trabajo se hubiera realizado secuencialmente en una sola línea.
​
- Cuándo usarlo: Es útil cuando quieres mantener un historial de proyecto ordenado y lineal, especialmente en ramas de características de corta duración que no han sido compartidas públicamente. Por ejemplo, si estás trabajando en una rama pequeña y quieres incorporar los últimos cambios de  master  antes de hacer un Pull Request, un rebase puede hacer que tu historial sea más fácil de revisar. Importante: Nunca hagas rebase en una rama que ya ha sido compartida y empujada a un repositorio remoto, ya que reescribir el historial de commits compartidos puede causar serios problemas de sincronización para otros desarrolladores.
 
En resumen:
 
- Usa  git merge  para preservar el historial completo y exacto, con sus ramificaciones y fusiones. Es más seguro para ramas compartidas.
​
- Usa  git rebase  para crear un historial lineal y más limpio, a costa de reescribir la historia de los commits. Solo hazlo en ramas locales y no compartidas.