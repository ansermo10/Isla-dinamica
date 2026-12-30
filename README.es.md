# Isla

[English](README.md) Â· **EspaÃ±ol**

Una Dynamic Island para Windows, hecha con Electron y PowerShell.

![La isla abriÃ©ndose: mÃºsica con letra, panel, tiempo, temporizador y una notificaciÃ³n](capturas/isla.webp)

<a href="https://github.com/ansermo10/Isla-dinamica/releases/latest"><img src="capturas/descargar.png" alt="Descargar para Windows" height="52"></a>

En la pÃ¡gina que se abre, pulsa `Instalar-Isla` (el archivo `.exe`). Es gratis y luego se actualiza sola.

| Panel | Temporizador | Tu PC |
| --- | --- | --- |
| ![Panel](capturas/panel.png) | ![Temporizador](capturas/temporizador.png) | ![Uso del PC](capturas/uso.png) |

| Letra | Discord | Temas |
| --- | --- | --- |
| ![Letra de la canciÃ³n](capturas/letra.png) | ![Llamada de Discord](capturas/discord.png) | ![Temas](capturas/temas.png) |

## QuÃ© hace

- **PresentaciÃ³n al instalar:** se deja a tu gusto viendo cada cambio en una isla de muestra.
- **Tres formas:** pÃ­ldora, cÃ­rculo y estilo iPhone.
- **MÃºsica:** carÃ¡tula, controles y letra sincronizada de lo que suene en Windows.
- **Discord:** quiÃ©n habla, quiÃ©n te llama, y silenciarte o salir desde la isla.
- **Temas:** color, tamaÃ±o y transparencia.
- **Tiempo:** temporizador, Pomodoro y cronÃ³metro, visibles con la isla en reposo.
- **Calendario:** notas, cuenta atrÃ¡s y recordatorios para las notas con hora (`17:30 dentista`).
- **Avisos:** notificaciones de Windows, baterÃ­a y no molestar.
- **PC:** procesador, memoria, disco, red, puertos y dispositivos de tu wifi.
- **Bandeja:** suelta archivos en la isla y arrÃ¡stralos luego a donde quieras.
- **No estorba:** con una ventana debajo se recoge en una lÃ­nea fina y deja libres las pestaÃ±as.
- **En espaÃ±ol y en inglÃ©s:** sigue el idioma de Windows, y se cambia en Ajustes.
- **Modo juego:** se esconde y casi se para con algo a pantalla completa.
- **Y ademÃ¡s:** el tiempo, portapapeles, cÃ¡mara, volumen con la rueda y punto de micrÃ³fono y cÃ¡mara en uso.

## Instalar

Descarga `Instalar-Isla` de la [Ãºltima versiÃ³n](../../releases/latest) y Ã¡brelo. DespuÃ©s se actualiza sola. Windows avisa la primera vez porque el programa no estÃ¡ firmado: Â«MÃ¡s informaciÃ³nÂ» y Â«Ejecutar de todas formasÂ».

TambiÃ©n hay un zip que no necesita instalarse. El resto de instrucciones estÃ¡n en [LEEME.txt](LEEME.txt).

## Desarrollo

Hace falta Windows y Node 22.

```
npm install
cd app && npm install && cd ..
npm start
npm run prueba:ayudante
npm run prueba:arranque
npm run prueba:novedades
npm run prueba:bienvenida
npm run prueba:ingles
npm run prueba:consumo
npm run instalador
```

| Archivo | Para quÃ© |
| --- | --- |
| `app/main.js` | Ventana, bandeja y permisos |
| `app/helper.ps1` | Todo lo que se le pide a Windows: volumen, mÃºsica, notificaciones y ventanas |
| `app/app.js` | Estados de la isla, mÃºsica y panel |
| `app/avisos.js` | Cola de avisos, notificaciones y baterÃ­a |
| `app/temporizador.js`, `bandeja.js`, `uso.js` | Pantallas |
| `app/discord.js`, `voz.js` | ConexiÃ³n local con Discord y su pantalla |
| `app/letras.js`, `letra.js` | Buscar la letra y seguirla |
| `app/actualizar.js`, `version.js` | Actualizaciones |
| `app/idiomas.js` | Todos los textos en inglÃ©s; para otro idioma basta otra lista |
| `app/bienvenida.*`, `temas.js` | PresentaciÃ³n y colores |
| `app/extras.js` | No molestar, recordatorios y punto de micrÃ³fono y cÃ¡mara |

Cada subida se prueba en Windows con GitHub Actions, que tambiÃ©n compara el consumo con la 1.2, instala Isla, la actualiza y la desinstala. Cuando en `main` cambia la versiÃ³n de `app/package.json`, se publica sola con las notas de `notas/`.

El logo de Discord sale de [Simple Icons](https://simpleicons.org). Discord es una marca de Discord Inc.; Isla no tiene relaciÃ³n con ellos.

## Privacidad

No envÃ­a datos a ningÃºn servidor propio. El tiempo se pide a Open-Meteo con tu ciudad o tu ubicaciÃ³n. La letra se busca en LRCLIB con el tÃ­tulo, el artista y la duraciÃ³n. Discord se habla por su canal local, y el permiso se guarda cifrado con tu cuenta de Windows. Las versiones nuevas se miran en GitHub. El historial del portapapeles vive en memoria y se borra al cerrar.

## Licencia

[MIT](LICENSE). Puedes usarla, cambiarla y compartirla si mantienes el aviso con el nombre del autor.
