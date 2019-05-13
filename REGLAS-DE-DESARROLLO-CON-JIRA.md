1.	Antes De empezar a desarrollar se de realizar una actualización del repositorio en el branch correspondiente a la iteración actual y la actualización de la base de datos.

> Ej: Si nos encontramos en la iteración 1 entonces se debe hacer

> ``$ git checkout iteracion1``

> ``$ git pull``

> ``$ dotnet ef database update``

2.	En Jira se debe cambiar el estado de la tarea asignada en la que se está trabajando a “EN CURSO”.
3.	Estimar el tiempo en caso de que no se encuentre estimado, y si no está de acuerdo con la estimación actual, modificarlo según su criterio.

4.	Cuando haya terminado el desarrollo de la tarea subir al repositorio cambiando el mensaje del “commit” según el número de tarea en JIRA. Ej: Si estaba trabajando en la tarea MUM-1, se debe poner en el mensaje “[MUM-1]: alguna descripción”.

5.	Una vez terminada la tarea registrar en JIRA el tiempo trabajado. Ej: Si ha trabajado en la tarea durante 6 horas y 20 minutos, se debe registrar “6h 20m” y cambiar el estado a “EN REVISION”.

6.	Se debe agregar al manual de usuario la funcionalidad  agreagada (si corresponde).

7.	Estar conectado a Slack todo el tiempo para responder cualquier duda o inconveniente y no retrasar al equipo
