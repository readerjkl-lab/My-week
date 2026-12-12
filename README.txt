MY WEEK — PRIMERA VERSIÓN (PWA)

CONTENIDO
- index.html, styles.css, app.js: aplicación.
- manifest.webmanifest, icon.svg: identidad e instalación.
- sw.js: caché para uso sin conexión.

FUNCIONES
- Agenda semanal y agenda diaria.
- Semana A/B y ejercicios transcritos de tu organizador.
- Registro de hábitos y notas.
- Historial de fuerza y sesiones de básquet.
- Registro manual de tiempo de pantalla.
- Registro personal de molestias.
- Recordatorios configurables.
- Tema del sistema, claro y oscuro.
- Exportación e importación de respaldo JSON.
- Datos guardados localmente en el navegador.

CÓMO PROBAR
1. Descomprime la carpeta.
2. Para probarla como PWA, publica los archivos en un hosting HTTPS estático.
   También puedes usar un servidor local de desarrollo.
3. Abre la URL en Chrome para Android.
4. Usa el menú de Chrome > "Instalar aplicación" o "Añadir a pantalla de inicio".
5. Abre My Week y concede permiso de notificaciones si quieres recordatorios.

IMPORTANTE
- Una PWA requiere HTTPS (salvo localhost) para service worker y varias APIs.
- Los recordatorios de esta primera versión se comprueban mientras la app está abierta
  y al volver a abrirla. Android/Chrome puede suspender la ejecución en segundo plano;
  no son alarmas garantizadas si la app está cerrada. Para notificaciones fiables
  incluso con la app cerrada, la siguiente fase debería ser una app Android nativa
  con AlarmManager/WorkManager y permisos apropiados.
- El tiempo de pantalla se registra manualmente. La lectura automática de Bienestar
  Digital requiere una integración Android nativa y permisos especiales.
- Los registros se guardan en localStorage del navegador. Exporta respaldos con
  regularidad. Borrar datos del navegador puede borrar el historial.
- Esta aplicación no ofrece diagnóstico médico. El registro de molestias es solo
  para anotar sensaciones y comentarlas con tu fisioterapeuta.
- Horarios de traslado y comidas son orientativos y editables en una versión futura.
- Los horarios de fin de semana respetan tu preferencia de no programar tareas
  escolares; el domingo incluye preparación logística para el lunes.
