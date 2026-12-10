# Digital Guardián Nodo 4D · Descargas

Este repositorio publica las versiones del agente **Digital Guardián Nodo 4D** para los equipos de los colegios. No contiene código fuente: solo los binarios de cada versión.

Cada versión (sección *Releases*) trae tres archivos:

- `DigitalGuardian.exe`: el agente.
- `DigitalGuardian.json`: la versión y el SHA-256 del agente.
- `DigitalGuardian.json.sig`: la firma digital (Ed25519) de ese manifiesto.

Los equipos solo instalan una versión si la firma corresponde a la llave que trae el agente instalado, si es más nueva que la que tienen y si el archivo descargado coincide con el SHA-256. El agente solo descarga: no envía ningún dato del equipo ni de los estudiantes.

## Uso

Al instalar el agente en cada equipo (PowerShell como administrador):

```powershell
.\DigitalGuardian.exe --install --school "Colegio" --room "Sala 1" --update-source github:Allocco14/digital-guardian-descargas
```

Desde entonces el equipo revisa este repositorio al arrancar y una vez al día, e instala sola cada versión nueva.

Este repositorio se transferirá a la cuenta de NODO 4D SAS.
