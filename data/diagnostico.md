# Diagnostico 2026-11-30 15:57 UTC
Duracion: 317 s

## Contadores
- boe_sumarios_leidos: 12
- coord_desde_geometria: 120
- errores_Catastro-coord: 5
- omitido_Catastro-coord: 115
- rc_consultadas: 120
- rc_omitidos_por_limite: 15

## Errores por servicio (hasta 6 ejemplos)
### Catastro-coord
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '46079A01600506'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '46215A13900213'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '46082A00100158'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '41007A00200195'} -> HTTP 500
- https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25240A00400215'} -> HTTP 500

## Capas WMS detectadas (primeras 25)
{
 "https://servicios.idee.es/wms-inspire/ocupacion-suelo": [
  "LC.LandCoverSurfaces",
  "LU.ExistingLandUse"
 ],
 "https://wms.mapama.gob.es/sig/Biodiversidad/MFE/wms.aspx": []
}

## Registro
Anuncios BOE candidatos por titulo: 214
Anuncios con fincas: 12 · RC a consultar: 120
Terminado.
