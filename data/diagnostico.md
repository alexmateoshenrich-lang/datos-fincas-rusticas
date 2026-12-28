# Diagnostico 2026-12-28 13:33 UTC
Duracion: 261 s

## Contadores
- boe_sumarios_leidos: 12
- coord_desde_geometria: 116
- errores_Catastro-INSPIRE: 4
- errores_Catastro-coord: 5
- omitido_Catastro-coord: 115
- rc_consultadas: 120
- rc_omitidos_por_limite: 79

## Errores por servicio (hasta 6 ejemplos)
### Catastro-coord
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '28134A00500105'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '15059A01700604'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '15059A01500233'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '15059A01700120'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '15059A01500488'} -> HTTP 500
### Catastro-INSPIRE
- 15059A01700604: sin geometria. Inicio: <?xml version='1.0' encoding="ISO-8859-1" standalone="no"?>
<ExceptionReport xmlns="http://www.opengis.net/ows/1.1" version="2.0.0">
<Exception exceptionCode="OperationProcessingFailed">
<Exception
- 15059A01500233: sin geometria. Inicio: <?xml version='1.0' encoding="ISO-8859-1" standalone="no"?>
<ExceptionReport xmlns="http://www.opengis.net/ows/1.1" version="2.0.0">
<Exception exceptionCode="OperationProcessingFailed">
<Exception
- 15059A01500488: sin geometria. Inicio: <?xml version='1.0' encoding="ISO-8859-1" standalone="no"?>
<ExceptionReport xmlns="http://www.opengis.net/ows/1.1" version="2.0.0">
<Exception exceptionCode="OperationProcessingFailed">
<Exception
- 15059A01400133: sin geometria. Inicio: <?xml version='1.0' encoding="ISO-8859-1" standalone="no"?>
<ExceptionReport xmlns="http://www.opengis.net/ows/1.1" version="2.0.0">
<Exception exceptionCode="OperationProcessingFailed">
<Exception

## Capas WMS detectadas (primeras 25)
{
 "https://servicios.idee.es/wms-inspire/ocupacion-suelo": [
  "LC.LandCoverSurfaces",
  "LU.ExistingLandUse"
 ],
 "https://wms.mapama.gob.es/sig/Biodiversidad/MFE/wms.aspx": []
}

## Registro
Anuncios BOE candidatos por titulo: 93
Anuncios con fincas: 6 · RC a consultar: 120
Terminado.
