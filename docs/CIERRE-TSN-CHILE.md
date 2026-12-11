# Lista de cierre y pruebas de TSN Chile

**Estado:** guía de verificación previa al build comercial. Las casillas siguen pendientes hasta hacer cada comprobación en el sitio y en Android.

## 1. Datos y conexión

- [ ] Abrir Trabajo, Servicios, Negocios y Panoramas con conexión. Confirmar que cada categoría solo muestra su contenido.
- [ ] Probar búsqueda global por cargo, negocio, comuna y título de panorama; probar los filtros de Trabajo y el botón «Ver todos».
- [ ] Confirmar que ofertas con fecha de cierre pasada y panoramas terminados ya no aparecen.
- [ ] Abrir las secciones con conexión para llenar la caché; activar modo avión y volver a consultarlas. Confirmar que se muestra el aviso de contenido guardado.
- [ ] Con la caché vacía y en modo avión, confirmar que el error es entendible y que «Reintentar» vuelve a consultar.
- [ ] Restaurar la conexión y comprobar que «Actualizar ofertas» reemplaza los resultados guardados por los actuales.
- [ ] Repetir en otro día y después de siete días: verificar que la caché vencida no se presente como información actual.
- [ ] Simular una respuesta lenta o un error temporal y comprobar el timeout, el reintento limitado y que la pantalla siga respondiendo.

## 2. Favoritos y compartir

- [ ] Guardar un aviso, una oferta y un panorama; cerrar y volver a abrir TSN Chile y confirmar que siguen en «Mis guardados».
- [ ] Quitar un elemento guardado y confirmar que desaparece de la lista.
- [ ] Probar el límite de 300 guardados y el caso de almacenamiento local lleno o bloqueado.
- [ ] En Android, compartir una oferta con el menú del sistema; cancelar y comprobar que la aplicación no muestra un error.
- [ ] Probar la alternativa de copiar al portapapeles y pegar el texto y enlace en otra aplicación.
- [ ] Borrar los datos de TSN Chile y confirmar que se borran los favoritos locales, sin afectar publicaciones o cuentas del servidor.

## 3. Pantallas, navegación y accesibilidad

- [ ] Abrir cada sección y usar «Volver». Confirmar que regresa a Inicio y devuelve el foco al control que abrió la vista.
- [ ] Abrir una pantalla y usar el botón Atrás físico/de Android. Debe cerrar primero la vista interna; el siguiente Atrás puede salir de la aplicación.
- [ ] Probar el botón Atrás mientras carga una búsqueda y después de mostrar resultados.
- [ ] Recorrer las tarjetas de Inicio con teclado: Enter y Espacio deben abrir la sección.
- [ ] Revisar etiquetas, foco visible, contraste y tamaño de toque en pantalla pequeña.
- [ ] Activar «Quitar animaciones» o «Reducir movimiento» en Android y confirmar que los paneles abren sin transición.

## 4. Formularios, autenticación y permisos de datos

- [ ] Enviar un aviso sin imagen y otro con JPG/PNG/WEBP válidos; verificar límites de tamaño, mensajes y estado pendiente de revisión.
- [ ] Probar errores de red al subir una imagen y enviar un aviso; no debe mostrarse éxito si el servidor no confirmó el envío.
- [ ] Confirmar que un usuario no administrador no puede listar pendientes ni moderar avisos; confirmar aprobación/rechazo solo con sesión autorizada.
- [ ] Revisar en Supabase las políticas RLS de avisos, ofertas, panoramas, solicitudes de administración y almacenamiento antes de publicar.
- [ ] Confirmar que las rutas de postulación y fuentes externas usan HTTPS y se abren fuera de la navegación interna.
- [ ] Revisar que la política de privacidad publicada coincida con caché local, favoritos, sesión administrativa y portapapeles.

## 5. Build Android y publicación

- [ ] Integrar en orden las propuestas apiladas: Fase 1 → Fase 2 → Fase 3 → Fase 4.
- [ ] Confirmar applicationId, versionCode, versionName, targetSdk y permisos del manifiesto antes del build final.
- [x] GitHub Actions compiló y subió el APK Debug de la versión 1.0.1 con API 36. [Abrir la ejecución y descargar TSN-Chile-Debug-APK](https://github.com/torresalejandroaltamirano/TSN-Chile/actions/runs/48709591691). El ZIP del artefacto tiene digest SHA-256 `f434dae91e60843215438d6bf7a2db6876408d251bd3c99cfa96e9a43e9bee10` y vence el 11 de marzo de 2027.\n- [ ] Build Release/AAB: la compilación llegó a empaquetar, pero la firma falló al descifrar la clave privada («Given final block not properly padded»). Los secretos están presentes, pero el keystore, alias o TSN_KEY_PASSWORD no forman una pareja válida. No se subió artefacto Release.\n- [ ] Tras corregir los secretos de firma, ejecutar el flujo manual con source_ref apuntando a la rama aprobada; comprobar APK/AAB, firma, paquete y versión.
- [ ] No subir keystores ni contraseñas al repositorio; comprobar que los secretos de firma están configurados en GitHub Actions.
- [ ] Instalar el artefacto Release en el Redmi 14C con Android 14 y un dispositivo/emulador Android 16; repetir las pruebas de red, guardados, compartir y botón Atrás.
- [ ] Confirmar que el artefacto, el SHA-256 y la versión coinciden antes de cargarlo a Play Console o Samsung Galaxy Store.
- [ ] Verificar el sitio público y sus enlaces HTTPS después de integrar los cambios a main.

## Revisiones completadas\n\n- [x] Sintaxis JavaScript de index.html comprobada con node --check.\n- [x] Manifiesto: INTERNET presente y cleartext desactivado.\n- [x] Se detectó y corrigió la versión de Android Gradle Plugin y el flujo Release para API 36, versión 1.0.1 y secretos de firma con nombres consistentes.\n- [x] Gradle 8.11.1 + AGP 8.10.0 compilaron el APK Debug (API 36) en GitHub Actions.\n- [ ] Release bloqueado por credenciales de firma inválidas para la clave privada; corregir `TSN_KEY_PASSWORD` y/o el keystore/alias en GitHub Secrets.\n- [ ] No se ejecutó el flujo `android-release.yml` manual porque habría encontrado la misma credencial de firma fallida.\n- [ ] No se completó una prueba interactiva en navegador ni en teléfono/emulador; no hay Android SDK, Gradle ni ADB disponibles en este espacio.\n\n## Riesgos y alcance comprobado

- La implementación actual del repositorio es HTML/JavaScript servida dentro de una app Android WebView; no es una aplicación Flutter.
- La caché y los favoritos usan almacenamiento local del WebView. No se sincronizan entre dispositivos y se pierden al borrar los datos de la aplicación.
- Se comprobó la sintaxis JavaScript con node --check; aún faltan compilación Release, pruebas manuales en el teléfono y validación de las políticas RLS.
- Las propuestas de código siguen en ramas/pull requests apilados. El sitio público no recibe estos cambios hasta que se integren a main.\n- Google Play exige API 36 para nuevas aplicaciones y actualizaciones desde el 31 de agosto de 2026. Referencia: [Requisitos de nivel de API de destino de Google Play](https://support.google.com/googleplay/android-developer/answer/11926878?hl=es).
