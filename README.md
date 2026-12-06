# Claude Wrapped · descargas

Tu año con Claude convertido en historias para compartir en Instagram y en los estados de WhatsApp, al estilo de los resúmenes anuales de las apps de música. En castellano, valencià o English.

> **Proyecto no oficial.** No está creado, revisado ni respaldado por Anthropic. "Claude" es una marca de Anthropic.

Este repositorio solo contiene las descargas. Están todas en la [última versión](https://github.com/carlesolucha/claudeWrapped-releases/releases/latest).

## Qué descargar

| Sistema | Archivo |
| --- | --- |
| Windows 10/11 | `Claude-Wrapped-Setup-<versión>.exe` |
| macOS con Apple Silicon (M1 o posterior) | `Claude-Wrapped-<versión>-mac-arm64.dmg` |
| macOS con Intel | `Claude-Wrapped-<versión>-mac-x64.dmg` |
| Linux | `Claude-Wrapped-<versión>-linux-x86_64.AppImage` |
| Móvil (Android y iPhone) | Nada: abre **[carlesolucha.github.io/claudeWrapped-releases](https://carlesolucha.github.io/claudeWrapped-releases/)** en el navegador |

Junto a los instaladores va `SHA256SUMS.txt` para comprobar que la descarga está entera.

### La primera vez

Los instaladores no están firmados con un certificado de pago, así que el sistema avisa:

- **Windows**: en «Windows protegió su PC», pulsa *Más información → Ejecutar de todas formas*.
- **macOS**: ábrela con clic derecho → *Abrir*, o en *Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente*. Si dice que está dañada, ejecuta en el Terminal: `xattr -dr com.apple.quarantine "/Applications/Claude Wrapped.app"`
- **Linux**: dale permiso de ejecución (`chmod +x Claude-Wrapped-*.AppImage`) y ábrela.

### En el móvil

Abre la web en el navegador. Para tenerla como una app:

- **iPhone (Safari)**: *Compartir → Añadir a pantalla de inicio*.
- **Android (Chrome)**: menú ⋮ → *Instalar app* (o *Añadir a pantalla de inicio*).

En el móvil se usan los chats de claude.ai (el ZIP de *Ajustes → Privacidad → Exportar datos*). Claude Code, la conexión directa con la cuenta y exportar el vídeo MP4 están solo en la app de escritorio; en el móvil, para compartir, haz capturas o graba la pantalla mientras ves las historias.

## Privacidad

- Todo se procesa en tu ordenador o en tu móvil: la app no tiene servidor propio y tus chats no se suben a ningún sitio.
- Solo si usas la historia con IA se envía un resumen (títulos y trozos de tus prompts, sin claves, correos, enlaces ni código) a Anthropic con tu API key, o se copia para que lo pegues tú en claude.ai.

## Licencia

[MIT](LICENSE).
