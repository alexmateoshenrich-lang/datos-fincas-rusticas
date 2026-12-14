# Diagnostico 2026-12-14 21:23 UTC
Duracion: 309 s

## Contadores
- boe_sumarios_leidos: 12
- coord_desde_geometria: 120
- errores_Catastro-DNPRC: 3
- errores_Catastro-coord: 5
- omitido_Catastro-coord: 115
- rc_consultadas: 120
- rc_omitidos_por_limite: 491

## Errores por servicio (hasta 6 ejemplos)
### Catastro-DNPRC
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCallejero.asmx/Consulta_DNPRC {'Provincia': '', 'Municipio': '', 'RC': '25178A00300180'} -> ConnectionError(ProtocolError('Connection aborted.', RemoteDisconnected('Remote end closed connection without response')))
- https://ovc.catastro.hacienda.gob.es/ovcservweb/OVCSWLocalizacionRC/OVCCallejero.asmx/Consulta_DNPRC {'Provincia': '', 'Municipio': '', 'RC': '25178A00300180'} -> ConnectionError(MaxRetryError('HTTPSConnectionPool(host=\'ovc.catastro.hacienda.gob.es\', port=443): Max retries exceeded with url: /ovcservweb/OVCSWLocalizacionRC/OVCCallejero.asmx/Consulta_DNPRC?Pro
- https://ovc.catastro.minhap.es/ovcservweb/OVCSWLocalizacionRC/OVCCallejero.asmx/Consulta_DNPRC {'Provincia': '', 'Municipio': '', 'RC': '25178A00300180'} -> ConnectionError(MaxRetryError('HTTPSConnectionPool(host=\'ovc.catastro.minhap.es\', port=443): Max retries exceeded with url: /ovcservweb/OVCSWLocalizacionRC/OVCCallejero.asmx/Consulta_DNPRC?Provincia
### Catastro-coord
- http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25178A00300180'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25178A00300181'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25178A00300194'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25178A00300195'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25178A00300196'} -> HTTP 500

## Capas WMS detectadas (primeras 25)
{
 "https://servicios.idee.es/wms-inspire/ocupacion-suelo": [
  "LC.LandCoverSurfaces",
  "LU.ExistingLandUse"
 ],
 "https://wms.mapama.gob.es/sig/Biodiversidad/MFE/wms.aspx": []
}

## Registro
Anuncios BOE candidatos por titulo: 87
Anuncios con fincas: 6 · RC a consultar: 120
Terminado.
