# Nexus CAD

CAD mecánico paramétrico de escritorio para Windows (piezas, ensamblajes, planos, simulación), con un asistente de IA local opcional (Nexus AI, mediante Ollama).

Este repositorio solo contiene las **descargas**. El código fuente completo viene dentro de cada ZIP.

## Descargar e instalar

1. En **[Releases](../../releases/latest)**, descarga `NexusCAD-<versión>-windows-x64.zip` (unos 320 MB).
2. Descomprímelo en una carpeta con una ruta corta, por ejemplo `C:\NexusCAD`.
3. Ejecuta `INSTALAR.bat`, o `NEXUS_CAD.bat` si prefieres usarlo sin instalar (modo portable).

Windows puede mostrar el aviso de SmartScreen («Windows protegió su PC») porque el programa no está firmado. Pulsa **Más información → Ejecutar de todas formas**. Encontrarás todos los detalles en `README_INSTALACION.txt`, dentro del ZIP.

Requisitos: Windows 10 u 11 de 64 bits. No hace falta instalar Python, porque viene incluido.

## Actualizar

Si ya tienes Nexus CAD instalado, no hace falta desinstalarlo.

**Desde internet** (solo la primera vez hay que configurar la dirección):

1. Abre **Ayuda → Actualizaciones…**
2. Como dirección de actualizaciones, pega:
   ```
   https://github.com/iasnipeghost75-blip/nexus-cad/releases/latest/download/nexuscad-actualizaciones.json
   ```
3. Pulsa **Buscar actualizaciones** y luego **Instalar**.

**Desde archivo:** descarga el `.zip` y su `.zip.sha256`, guárdalos en la misma carpeta y usa **Ayuda → Actualizaciones… → Instalar desde archivo…**

En los dos casos el programa comprueba la suma SHA-256 y prueba que la versión nueva arranca antes de activarla. Tus piezas y ajustes no se tocan, y puedes volver a la versión anterior desde la misma ventana.

## Formatos

Abre y exporta STEP e IGES (sólido exacto), y STL, OBJ y 3MF (malla). Los archivos nativos de SolidWorks (`.sldprt`, `.sldasm`) no se pueden abrir porque su formato es cerrado: pide que te los exporten a **STEP AP214**.

## Licencia

GPL-3.0. Consulta [LICENSE](LICENSE). Las licencias de terceros están en `THIRD_PARTY_NOTICES.txt` y en la carpeta `licenses/` del ZIP.
