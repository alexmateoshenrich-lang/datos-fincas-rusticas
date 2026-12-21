# Diagnostico 2026-12-21 12:09 UTC
Duracion: 267 s

## Contadores
- boe_sumarios_leidos: 12
- coord_desde_geometria: 120
- errores_Catastro-coord: 5
- omitido_Catastro-coord: 115
- rc_consultadas: 120
- rc_omitidos_por_limite: 175

## Errores por servicio (hasta 6 ejemplos)
### Catastro-coord
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25178A00300180'} -> HTTP 500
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
Anuncios BOE candidatos por titulo: 64
Anuncios con fincas: 4 · RC a consultar: 120
Terminado.
