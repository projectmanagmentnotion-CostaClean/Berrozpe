# Berrozpe Control: registro de publicacion legal

Fecha de preparacion: 2026-12-09
Base de trabajo: Production de `instalberrozpe-web`, commit `1a21c3c1089c802dbb93610f96ba81e4cd620e0d`.

## Aprobacion y trazabilidad

El responsable confirmo en Codex que las versiones sucesoras 1.0 de privacidad y condiciones en los cuatro idiomas corresponden a las versiones revisadas por asesoria y autorizo su publicacion en `instalberrozpe.com`. La aprobacion de asesoria se registra como declaracion del responsable; no se atribuye una firma o dictamen independiente no disponible en este repositorio.

Los SHA-256 siguientes corresponden a los archivos fuente recibidos y verificados antes de los ajustes editoriales de publicacion:

| Idioma | JSON fuente aprobado | JSON listo para publicar | Privacidad: hash de secciones | Condiciones: hash de secciones |
| --- | --- | --- | --- | --- |
| ES | `0EA931A1A48E75149514D268AC50E345E56200BDBAE78E8C9D2525C1FF125E6E` | `5A3B2ECEFFDB6297784CBB0FC01E396851AF1674EC26498AE6DA2D8F0C6095E0` | `45AEC4CAFF840CDB36A2D08A48BA2A057FEF0AD18273BD787A3A090C36BF1449` | `7ECA971D959012A380DB4B7066554DB4A50A73190C6497A8986830B7E4332A9D` |
| CA | `09F74C7BAF28AEC33C435474E503C7811D74E02268EF8506665E37652AAD740B` | `61D9032CBAF786E11107723520E54EFF3C4CC3D7F428E6A58418C5F8BCB27F2E` | `AF6AC5D1A0CF05809F78BA9C81B7B89A737B52D2FEF4418A23ACF52B678FAF0C` | `BE72E6F5C043451D936C72BC52FF6B347D074134AE8201B04091D5D367D52B6E` |
| EN | `38757F4B00B06590989F2906BDBE4345F40E8FCD548A8BDE959AEBBEC9AC6AD9` | `47D84ADDED51037919046EC554FD7E7C591A0C88DE6FF0A3658C7B561E8EE680` | `43D480616D10D4D4AC39C8788FF7A458F902FD7D1B87F392F273A61CBF8DAB9F` | `B4E2DED3F9590D1881F81BF3676FA413144E6294242364F70106C0C2447BBA65` |
| DE | `2D7355D93658309A9259F32D3E0F50E513DC13122940CE4C64AEF3212441C3DB` | `8A14465DDC88564460FA7C58718EFD5854246143905C7FB3E39AD69346471C86` | `626F68EFB862508D78A6F076603E5CB28EA14EC9CA45E9601510A093C94C51C7` | `1BDD1F705AB7DF82068FB2F05F56945F6C84377381C1DE1DB2E35D7D0B316612` |

Los bloques `sections` de privacidad y condiciones se compararon contra cada JSON fuente aprobado y son identicos. Los ajustes del candidato afectan solo a avisos internos de borrador, presentacion introductoria y metadatos SEO; no cambian clausulas. La version efectiva se identificara por la fecha del deployment Production; no se ha anticipado una fecha efectiva en el texto.

## Rutas candidatas

- Descripcion: `/es|ca|en|de/berrozpe-control/`
- Privacidad: `/es/berrozpe-control/privacidad/`, `/ca/berrozpe-control/privacitat/`, `/en/berrozpe-control/privacy/`, `/de/berrozpe-control/datenschutz/`
- Condiciones: `/es/berrozpe-control/terminos/`, `/ca/berrozpe-control/termes/`, `/en/berrozpe-control/terms/`, `/de/berrozpe-control/nutzungsbedingungen/`

Las 12 rutas responden localmente, son indexables y estan en el sitemap de la build candidata. En la comprobacion previa de dominio Production, las tres URLs espanolas requeridas por Google Branding devolvieron 404. Este registro no afirma que las paginas esten publicadas.

## Retrospectiva DDF 1.1.0

- Problema: el sitio Production estaba en una base mas reciente que el workspace con cambios locales y paginas nuevas aun no desplegadas.
- Evidencia/causa: `instalberrozpe-web` Production y `master` estaban en `1a21c3c`; el workspace principal tenia cambios no comprometidos y las rutas publicas devolvian 404.
- Solucion aplicada: worktree limpio desde el SHA Production, comparacion SHA-256 de los cuatro textos aprobados, preservacion de los bloques legales, cambio limitado a metadatos/presentacion, build estatica de 57 paginas y verificacion de las 12 rutas/sitemap.
- Resultado y riesgo: candidato local validado; no se ha creado deployment ni se ha cambiado Production. Falta publicar y comprobar de nuevo URLs publicas.
- Transferencia: posible pauta reusable para separar aprobacion inmutable del cuerpo legal de cambios editoriales de publicacion. No se modifica DDF ni se abre una PR en esta tarea.