# Diagnostico 2026-12-07 15:56 UTC
Duracion: 318 s

## Contadores
- boe_sumarios_leidos: 12
- coord_desde_geometria: 120
- errores_Catastro-coord: 5
- omitido_Catastro-coord: 115
- rc_consultadas: 120
- rc_omitidos_por_limite: 325

## Errores por servicio (hasta 6 ejemplos)
### Catastro-coord
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '23082A00500630'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '50054A01000291'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '50054A01000292'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '50054A00200547'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '50054A00200275'} -> HTTP 500

## Capas WMS detectadas (primeras 25)
{
 "https://servicios.idee.es/wms-inspire/ocupacion-suelo": [
  "LC.LandCoverSurfaces",
  "LU.ExistingLandUse"
 ],
 "https://wms.mapama.gob.es/sig/Biodiversidad/MFE/wms.aspx": []
}

## Registro
Anuncios BOE candidatos por titulo: 182
Anuncios con fincas: 10 · RC a consultar: 120
Terminado.
