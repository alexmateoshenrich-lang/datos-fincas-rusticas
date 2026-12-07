# Datos recogidos el 2026-12-07 15:56 UTC
Anuncios BOE con fincas: 10 · parcelas consultadas: 120
Fuentes: API BOE (ultimos 14 dias) + Catastro (datos no protegidos) + WMS ocupacion del suelo.
Estado de los servicios (errores = fallos de red/servidor durante esta ejecucion):
- BOE-API: 0 errores · OK
- BOE-texto: 0 errores · OK
- BOE-pdf: 0 errores · OK
- Catastro-DNPRC: 0 errores · OK
- Catastro-coord: 5 errores · ejemplo: https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '23082A00500630'} -> HTTP 500
- Catastro-INSPIRE: 0 errores · OK
- WMS-capacidades: 0 errores · OK
- WMS-info: 0 errores · OK

Importante: 'clase_catastro' sale del cultivo catastral por superficie (monte si >=60% monte/arbolado/matorral).
La ocupacion del suelo (WMS) es una segunda fuente: compararla con el cultivo catastral para el semaforo.

## BOE-B-2026-39968 · 2026-12-03 · Anuncio de la Confederación Hidrográfica del Guadalquivir por el que se somete a información pública la solicitud de aprovechamiento de pastos en el Dominio Público Hidráulico del Embalse de Siles, en ambas márgenes (parte de la parcela 23082A005006300000ZS), término municipal de Siles (Jaén). Referencia: 23094-1859-2026-04.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39968 · https://www.boe.es/boe/dias/2026/12/03/pdfs/BOE-B-2026-39968.pdf
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 23082A005006300000ZS | SILES (JAÉN) | 0/0 | 82.118 | sin datos | - | 2 | 38.40622,-2.60369 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.b6d414b1-c342-4b37-9e3b-91d0d837e138","geometry":{"type":"Polyg |

## BOE-B-2026-39859 · 2026-12-02 · Resolución de la Delegación del Gobierno en Aragón por la que se convoca el levantamiento de actas previas a la ocupación de las fincas afectadas por el proyecto PEol-253, que comprende la línea eléctrica a 400kV para la evacuación de la instalación eólica Cabezuelas, en los términos municipales de Bordalba, Embid de Ariza, Bubierca, Castejón de las Armas, Ateca y Terrer en la provincia de Zaragoza.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39859 · https://www.boe.es/boe/dias/2026/12/02/pdfs/BOE-B-2026-39859.pdf
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 6.0 ha: 50054A01000480, 50054A01000420
- Parcelas colindantes verificadas con cartografia: 4 parcelas, 4.84 ha: 50054A00200101, 50054A00200120, 50054A00200151, 50054A00200119
- Parcelas colindantes verificadas con cartografia: 3 parcelas, 4.09 ha: 50054A00200275, 50054A00200274, 50054A00200277
- Parcelas colindantes verificadas con cartografia: 4 parcelas, 4.03 ha: 50076A00100373, 50076A00100377, 50076A00100379, 50076A00100383
- Parcelas colindantes verificadas con cartografia: 3 parcelas, 3.46 ha: 50054A01000183, 50054A01000170, 50054A01000162
- Parcelas colindantes verificadas con cartografia: 5 parcelas, 3.0 ha: 50256A01100026, 50256A01100020, 50256A01100022, 50256A01100028, 50256A01100023
- Parcelas colindantes verificadas con cartografia: 3 parcelas, 2.51 ha: 50256A01100070, 50256A01100071, 50256A01100067
- Parcelas colindantes verificadas con cartografia: 4 parcelas, 2.25 ha: 50054A00200547, 50054A00200550, 50054A00200548, 50054A00200561
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 1.43 ha: 50096A00100020, 50096A00100019
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 1.12 ha: 50076A00100558, 50076A00100556
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 1.06 ha: 50096A00100254, 50096A00100252
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 1.04 ha: 50096A00100013, 50096A00100009
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 0.48 ha: 50096A01300011, 50096A01300132
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 50054A01000291 | BORDALBA (ZARAGOZA) | 10/291 | 0.641 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43965,-2.10065 | - |
| 50054A01000292 | BORDALBA (ZARAGOZA) | 10/292 | 0.298 | dudoso (0% monte) | PASTOS | 0 | 41.43801,-2.10082 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.b9b800d2-4736-4948-91ef-2457ac29fa33","geometry":{"type":"Polyg |
| 50054A00200547 | BORDALBA (ZARAGOZA) | 2/547 | 0.388 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42196,-2.04002 | - |
| 50054A00200275 | BORDALBA (ZARAGOZA) | 2/275 | 0.861 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43200,-2.06591 | - |
| 50054A00200274 | BORDALBA (ZARAGOZA) | 2/274 | 0.819 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43150,-2.06602 | - |
| 50054A00200550 | BORDALBA (ZARAGOZA) | 2/550 | 0.726 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42291,-2.04021 | - |
| 50054A01000132 | BORDALBA (ZARAGOZA) | 10/132 | 0.803 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43707,-2.08237 | - |
| 50054A00100115 | BORDALBA (ZARAGOZA) | 1/115 | 0.58 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43693,-2.07767 | - |
| 50054A01000386 | BORDALBA (ZARAGOZA) | 10/386 | 0.34 | dudoso (0% monte) | PASTOS | 0 | 41.43588,-2.09227 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.10425b8f-7253-478a-8448-1a20acdd0924","geometry":{"type":"Polyg |
| 50054A01000275 | BORDALBA (ZARAGOZA) | 10/275 | 1.265 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.44057,-2.10002 | - |
| 50054A01000419 | BORDALBA (ZARAGOZA) | 10/419 | 2.686 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43405,-2.10309 | - |
| 50054A01000422 | BORDALBA (ZARAGOZA) | 10/422 | 1.762 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43331,-2.09703 | - |
| 50054A01000480 | BORDALBA (ZARAGOZA) | 10/480 | 0.714 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43270,-2.09986 | - |
| 50054A01000420 | BORDALBA (ZARAGOZA) | 10/420 | 5.288 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43200,-2.10197 | - |
| 50054A00200101 | BORDALBA (ZARAGOZA) | 2/101 | 1.403 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42892,-2.05358 | - |
| 50054A00200486 | BORDALBA (ZARAGOZA) | 2/486 | 1.045 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42716,-2.04132 | - |
| 50054A00200489 | BORDALBA (ZARAGOZA) | 2/489 | 1.726 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42573,-2.04029 | - |
| 50054A00200548 | BORDALBA (ZARAGOZA) | 2/548 | 0.507 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42243,-2.04007 | - |
| 50054A00200631 | BORDALBA (ZARAGOZA) | 2/631 | 0.197 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43272,-2.06139 | - |
| 50054A00100147 | BORDALBA (ZARAGOZA) | 1/147 | 0.739 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43595,-2.07372 | - |
| 50054A01000183 | BORDALBA (ZARAGOZA) | 10/183 | 1.847 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.44036,-2.08739 | - |
| 50054A00200140 | BORDALBA (ZARAGOZA) | 2/140 | 0.796 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43159,-2.05352 | - |
| 50054A00200584 | BORDALBA (ZARAGOZA) | 2/584 | 1.532 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43389,-2.06480 | - |
| 50054A00200120 | BORDALBA (ZARAGOZA) | 2/120 | 2.026 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42902,-2.05180 | - |
| 50054A01000172 | BORDALBA (ZARAGOZA) | 10/172 | 0.073 | dudoso (0% monte) | PASTOS | 0 | 41.44014,-2.08888 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.2211762c-c54f-45b8-8012-e9b52304a964","geometry":{"type":"Polyg |
| 50054A00200277 | BORDALBA (ZARAGOZA) | 2/277 | 2.406 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43199,-2.06424 | - |
| 50054A00200561 | BORDALBA (ZARAGOZA) | 2/561 | 0.634 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42202,-2.04106 | - |
| 50054A00200151 | BORDALBA (ZARAGOZA) | 2/151 | 0.987 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42978,-2.05294 | - |
| 50054A00200119 | BORDALBA (ZARAGOZA) | 2/119 | 0.421 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43045,-2.05228 | - |
| 50054A01000170 | BORDALBA (ZARAGOZA) | 10/170 | 0.686 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43922,-2.08716 | - |
| 50054A00100121 | BORDALBA (ZARAGOZA) | 1/121 | 0.55 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.43468,-2.07397 | - |
| 50054A00200516 | BORDALBA (ZARAGOZA) | 2/516 | 0.639 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42488,-2.03801 | - |
| 50054A00200563 | BORDALBA (ZARAGOZA) | 2/563 | 0.47 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.42150,-2.04288 | - |
| 50054A01000286 | BORDALBA (ZARAGOZA) | 10/286 | 0.198 | dudoso (0% monte) | PASTOS | 0 | 41.44185,-2.10048 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.63729160-fd87-4443-b58c-f230706f3139","geometry":{"type":"Polyg |
| 50054A01000162 | BORDALBA (ZARAGOZA) | 10/162 | 0.93 | dudoso (0% monte) | PASTOS | 0 | 41.43889,-2.08701 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.623df2be-773e-46d6-a4f1-beb846a6c099","geometry":{"type":"Polyg |
| 50076A00200032 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 2/32 | 0.478 | dudoso (0% monte) | PASTOS | 0 | 41.30815,-1.80511 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.2814379c-d619-4090-8abc-ff116a701f3f","geometry":{"type":"Polyg |
| 50076A00100373 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/373 | 0.919 | dudoso (0% monte) | PASTOS | 0 | 41.31941,-1.82382 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.13b54f91-3265-4fe8-8d78-1c1534a4db6d","geometry":{"type":"Polyg |
| 50076A00200029 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 2/29 | 0.285 | dudoso (0% monte) | PASTOS | 0 | 41.30933,-1.80533 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.9219986d-d219-43e8-9f97-2f3a215a70d9","geometry":{"type":"Polyg |
| 50076A00100558 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/558 | 0.594 | dudoso (0% monte) | PASTOS | 0 | 41.31191,-1.82136 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.a316c104-d9c7-4739-af64-ec27ccb866a1","geometry":{"type":"Polyg |
| 50076A00200096 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 2/96 | 0.466 | no_monte (0% monte) | ALMENDRO SECANO | 0 | 41.30755,-1.80709 | - |
| 50076A00400079 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 4/79 | 0.436 | dudoso (0% monte) | PASTOS | 0 | 41.30677,-1.81915 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.0e4a999e-de03-4f38-a576-ceac145f73a9","geometry":{"type":"Polyg |
| 50076A00400203 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 4/203 | 0.294 | dudoso (0% monte) | PASTOS | 0 | 41.30425,-1.81284 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.0d578044-5fc2-4094-821e-371695a84ad4","geometry":{"type":"Polyg |
| 50076A00100556 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/556 | 0.522 | dudoso (0% monte) | PASTOS | 0 | 41.31110,-1.82181 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.f45ee472-fa6e-458c-80e4-8c05a22137d3","geometry":{"type":"Polyg |
| 50076A00400137 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 4/137 | 0.176 | dudoso (0% monte) | PASTOS | 0 | 41.30608,-1.81726 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.fccdb22e-3de8-42e8-a761-ffe5f4a23743","geometry":{"type":"Polyg |
| 50076A00100563 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/563 | 0.297 | dudoso (0% monte) | PASTOS | 0 | 41.31279,-1.82206 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.df7ef9f9-308f-4e12-b3eb-1e5ff5c3a15f","geometry":{"type":"Polyg |
| 50076A00400181 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 4/181 | 1.111 | dudoso (0% monte) | PASTOS | 0 | 41.30542,-1.81553 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.4d152cc9-228d-4373-aae3-ec8a9e1e5dc4","geometry":{"type":"Polyg |
| 50076A00100377 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/377 | 0.106 | no_monte (0% monte) | FRUTALES SECANO | 0 | 41.31710,-1.82288 | - |
| 50076A00100379 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/379 | 0.373 | no_monte (0% monte) | FRUTALES SECANO | 0 | 41.31694,-1.82320 | - |
| 50076A00100565 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/565 | 0.667 | dudoso (0% monte) | PASTOS | 0 | 41.31337,-1.82240 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.9d2e9a99-af88-4ff5-9396-e06da60431da","geometry":{"type":"Polyg |
| 50076A00400158 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 4/158 | 0.815 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.30532,-1.81774 | - |
| 50076A00100072 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/72 | 0.075 | dudoso (0% monte) | PASTOS | 0 | 41.31905,-1.82484 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.485044df-abf3-46d5-b43d-188168cb7c42","geometry":{"type":"Polyg |
| 50076A00100311 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/311 | 0.043 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 41.31886,-1.82558 | - |
| 50076A00200014 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 2/14 | 0.483 | monte (100% monte) | MATORRAL | 0 | 41.31156,-1.80074 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.f350b534-dcde-43f6-92a3-3d0ce81dde04","geometry":{"type":"Polyg |
| 50076A00100383 | CASTEJON DE LAS ARMAS (ZARAGOZA) | 1/383 | 2.635 | dudoso (0% monte) | PASTOS | 0 | 41.31786,-1.82353 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.a80966d4-9a57-4de5-86d3-95f746f196ad","geometry":{"type":"Polyg |
| 50256A01100026 | TERRER (ZARAGOZA) | 11/26 | 0.801 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34349,-1.75736 | - |
| 50256A01100070 | TERRER (ZARAGOZA) | 11/70 | 1.097 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34152,-1.75881 | - |
| 50256A01100071 | TERRER (ZARAGOZA) | 11/71 | 0.84 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34245,-1.75843 | - |
| 50256A01100076 | TERRER (ZARAGOZA) | 11/76 | 0.072 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34325,-1.75826 | - |
| 50256A01100077 | TERRER (ZARAGOZA) | 11/77 | 0.317 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34404,-1.75859 | - |
| 50256A01100020 | TERRER (ZARAGOZA) | 11/20 | 0.383 | no_monte (0% monte) | LABOR -TIERRA ARABLE | 0 | 41.34491,-1.75759 | - |
| 50256A01100022 | TERRER (ZARAGOZA) | 11/22 | 0.796 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34484,-1.75692 | - |
| 50256A01100067 | TERRER (ZARAGOZA) | 11/67 | 0.574 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34064,-1.75882 | - |
| 50256A01100028 | TERRER (ZARAGOZA) | 11/28 | 0.722 | no_monte (0% monte) | VIÑA SECANO | 0 | 41.34400,-1.75601 | - |
| 50256A01100023 | TERRER (ZARAGOZA) | 11/23 | 0.303 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34414,-1.75762 | - |
| 50256A01100024 | TERRER (ZARAGOZA) | 11/24 | 0.144 | no_monte (0% monte) | VIÑA SECANO | 0 | 41.34383,-1.75813 | - |
| 50256A01100064 | TERRER (ZARAGOZA) | 11/64 | 0.074 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.34061,-1.75622 | - |
| 50096A00100254 | EMBID DE ARIZA (ZARAGOZA) | 1/254 | 0.535 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.37915,-2.00756 | - |
| 50096A01100461 | EMBID DE ARIZA (ZARAGOZA) | 11/461 | 0.315 | dudoso (0% monte) | PASTOS | 0 | 41.35964,-1.97925 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.9e967a8b-ba61-47ee-9e20-f0c5ee77170d","geometry":{"type":"Polyg |
| 50096A01300011 | EMBID DE ARIZA (ZARAGOZA) | 13/11 | 0.212 | monte (100% monte) | MATORRAL | 0 | 41.36857,-1.99940 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.e5ed1371-02d9-42ab-98fc-286450e1c108","geometry":{"type":"Polyg |
| 50096A01300132 | EMBID DE ARIZA (ZARAGOZA) | 13/132 | 0.265 | dudoso (0% monte) | PASTOS | 0 | 41.36809,-1.99914 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.efcdc557-e078-428c-8e2e-308874f10cea","geometry":{"type":"Polyg |
| 50096A01100455 | EMBID DE ARIZA (ZARAGOZA) | 11/455 | 0.535 | dudoso (0% monte) | PASTOS | 0 | 41.36016,-1.98352 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.4909118e-83eb-465a-b7ea-45bc4658b461","geometry":{"type":"Polyg |
| 50096A00100252 | EMBID DE ARIZA (ZARAGOZA) | 1/252 | 0.52 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.37958,-2.00848 | - |
| 50096A01300176 | EMBID DE ARIZA (ZARAGOZA) | 13/176 | 0.498 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36490,-1.99515 | - |
| 50096A00700141 | EMBID DE ARIZA (ZARAGOZA) | 7/141 | 0.323 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36394,-1.93887 | - |
| 50096A00100013 | EMBID DE ARIZA (ZARAGOZA) | 1/13 | 0.511 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.38743,-2.00814 | - |
| 50096A00100020 | EMBID DE ARIZA (ZARAGOZA) | 1/20 | 0.637 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.38820,-2.00576 | - |
| 50096A00800119 | EMBID DE ARIZA (ZARAGOZA) | 8/119 | 0.188 | monte (100% monte) | MATORRAL | 0 | 41.36416,-1.94188 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.3040f90e-b965-4714-a3e6-a39ff9b91a11","geometry":{"type":"Polyg |
| 50096A01300133 | EMBID DE ARIZA (ZARAGOZA) | 13/133 | 0.646 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36699,-1.99946 | - |
| 50096A00100019 | EMBID DE ARIZA (ZARAGOZA) | 1/19 | 0.791 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.38788,-2.00580 | - |
| 50096A00100009 | EMBID DE ARIZA (ZARAGOZA) | 1/9 | 0.524 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.38708,-2.00947 | - |
| 50096A00600248 | EMBID DE ARIZA (ZARAGOZA) | 6/248 | 0.397 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36775,-1.93112 | - |
| 50096A00800090 | EMBID DE ARIZA (ZARAGOZA) | 8/90 | 7.826 | monte (100% monte) | MATORRAL | 0 | 41.36671,-1.94451 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.51bd5b30-fec8-455b-af24-890803227155","geometry":{"type":"Polyg |
| 50096A00100242 | EMBID DE ARIZA (ZARAGOZA) | 1/242 | 0.403 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.38329,-2.01011 | - |
| 50096A00100100 | EMBID DE ARIZA (ZARAGOZA) | 1/100 | 0.349 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.38299,-2.00963 | - |
| 50096A00100854 | EMBID DE ARIZA (ZARAGOZA) | 1/854 | 0.883 | dudoso (0% monte) | PASTOS | 0 | 41.37786,-2.00454 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.88daa4eb-592c-4bbe-833d-ddca2186d841","geometry":{"type":"Polyg |
| 50096A01300013 | EMBID DE ARIZA (ZARAGOZA) | 13/13 | 0.278 | dudoso (0% monte) | PASTOS | 0 | 41.36921,-1.99938 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.8e465ff5-db23-4eeb-9fda-4b2270021c51","geometry":{"type":"Polyg |
| 50096A01100442 | EMBID DE ARIZA (ZARAGOZA) | 11/442 | 0.981 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.35658,-1.98190 | - |
| 50096A00800102 | EMBID DE ARIZA (ZARAGOZA) | 8/102 | 0.711 | monte (100% monte) | MATORRAL | 0 | 41.36347,-1.94627 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.08664663-4bc0-4d61-b352-ccfcd0321c99","geometry":{"type":"Polyg |
| 50096A00900323 | EMBID DE ARIZA (ZARAGOZA) | 9/323 | 0.257 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 41.35476,-1.96453 | - |
| 50096A00900322 | EMBID DE ARIZA (ZARAGOZA) | 9/322 | 0.259 | no_monte (0% monte) | FRUTALES SECANO | 0 | 41.35494,-1.96446 | - |
| 50096A00600238 | EMBID DE ARIZA (ZARAGOZA) | 6/238 | 1.188 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.37011,-1.92928 | - |
| 50096A00600251 | EMBID DE ARIZA (ZARAGOZA) | 6/251 | 0.587 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36894,-1.93043 | - |
| 50096A00600239 | EMBID DE ARIZA (ZARAGOZA) | 6/239 | 0.436 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36982,-1.92864 | - |
| 50096A01100346 | EMBID DE ARIZA (ZARAGOZA) | 11/346 | 124.086 | monte (85% monte) | MATORRAL | 0 | 41.36039,-1.98732 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.ae81ed47-5c7c-429c-b0b3-d1fa5380dd63","geometry":{"type":"Polyg |
| 50096A01100385 | EMBID DE ARIZA (ZARAGOZA) | 11/385 | 0.16 | monte (100% monte) | MATORRAL | 0 | 41.36352,-1.99471 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.c02d04ed-4a9b-4e5a-afd1-1a3d717e49b2","geometry":{"type":"Polyg |
| 50096A01100369 | EMBID DE ARIZA (ZARAGOZA) | 11/369 | 0.975 | no_monte (25% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36013,-1.98994 | - |
| 50096A01100454 | EMBID DE ARIZA (ZARAGOZA) | 11/454 | 0.634 | dudoso (0% monte) | PASTOS | 0 | 41.36029,-1.98495 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.3142ce65-d70d-48da-a830-53219b2851f7","geometry":{"type":"Polyg |
| 50096A01100457 | EMBID DE ARIZA (ZARAGOZA) | 11/457 | 2.447 | monte (100% monte) | MATORRAL | 0 | 41.35924,-1.98193 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.2e22272e-81bc-4143-a93d-12028c2622ea","geometry":{"type":"Polyg |
| 50096A01100432 | EMBID DE ARIZA (ZARAGOZA) | 11/432 | 0.68 | dudoso (0% monte) | PASTOS | 0 | 41.35461,-1.97745 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.f6080a9c-5112-4bf8-a33d-3b3b23168f3e","geometry":{"type":"Polyg |
| 50096A01000005 | EMBID DE ARIZA (ZARAGOZA) | 10/5 | 8.427 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.35206,-1.97496 | - |
| 50096A01000006 | EMBID DE ARIZA (ZARAGOZA) | 10/6 | 0.028 | no_monte (0% monte) | PASTOS | 2 | 41.35253,-1.97102 | - |
| 50096A00900508 | EMBID DE ARIZA (ZARAGOZA) | 9/508 | 0.729 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.35269,-1.96970 | - |
| 50096A00900507 | EMBID DE ARIZA (ZARAGOZA) | 9/507 | 3.88 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 41.35282,-1.96846 | - |
| 50096A00900327 | EMBID DE ARIZA (ZARAGOZA) | 9/327 | 5.172 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 41.35495,-1.96776 | - |
| 50096A00900326 | EMBID DE ARIZA (ZARAGOZA) | 9/326 | 1.307 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 41.35391,-1.96660 | - |
| 50096A00900328 | EMBID DE ARIZA (ZARAGOZA) | 9/328 | 6.414 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 41.35386,-1.96519 | - |
| 50096A00900460 | EMBID DE ARIZA (ZARAGOZA) | 9/460 | 1.515 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.35279,-1.96411 | - |
| 50096A00800127 | EMBID DE ARIZA (ZARAGOZA) | 8/127 | 355.529 | monte (93% monte) | MATORRAL | 0 | 41.35274,-1.95250 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.4bfb1338-83b4-473f-ae3f-d43073fd75bb","geometry":{"type":"Polyg |
| 50096A00700135 | EMBID DE ARIZA (ZARAGOZA) | 7/135 | 51.145 | monte (100% monte) | MATORRAL | 0 | 41.36598,-1.93688 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.5e8c5f9f-88a4-40d5-96e2-559dd0ed6c70","geometry":{"type":"Polyg |
| 50096A00600244 | EMBID DE ARIZA (ZARAGOZA) | 6/244 | 2.629 | monte (100% monte) | MATORRAL | 0 | 41.36769,-1.93032 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.3c116677-1f31-4d13-b55b-75e6cee1cf93","geometry":{"type":"Polyg |
| 50096A00600242 | EMBID DE ARIZA (ZARAGOZA) | 6/242 | 9.121 | monte (100% monte) | MATORRAL | 0 | 41.36867,-1.92808 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.e3e95c4d-17e4-415f-a005-ca5ddf3e303a","geometry":{"type":"Polyg |
| 50096A00600229 | EMBID DE ARIZA (ZARAGOZA) | 6/229 | 10.878 | dudoso (0% monte) | PASTOS | 0 | 41.37232,-1.92594 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.4747cde6-8b98-4f20-9ed8-ceb41e87245b","geometry":{"type":"Polyg |
| 50096A00700142 | EMBID DE ARIZA (ZARAGOZA) | 7/142 | 0.691 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36554,-1.93738 | - |
| 50096A00100260 | EMBID DE ARIZA (ZARAGOZA) | 1/260 | 0.265 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.37669,-2.00400 | - |
| 50096A01100488 | EMBID DE ARIZA (ZARAGOZA) | 11/488 | 0.206 | monte (100% monte) | MATORRAL | 0 | 41.35726,-1.98291 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.4a034d8d-5e51-4153-b5c2-136232119f9c","geometry":{"type":"Polyg |
| 50096A00800101 | EMBID DE ARIZA (ZARAGOZA) | 8/101 | 0.422 | monte (100% monte) | PINAR MADERABLE | 0 | 41.36247,-1.94608 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.7c61218f-e202-445f-a097-211e5c6c3b13","geometry":{"type":"Polyg |
| 50096A00100238 | EMBID DE ARIZA (ZARAGOZA) | 1/238 | 0.262 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.38370,-2.01132 | - |
| 50096A01300175 | EMBID DE ARIZA (ZARAGOZA) | 13/175 | 0.436 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36796,-2.00016 | - |
| 50096A01300131 | EMBID DE ARIZA (ZARAGOZA) | 13/131 | 0.522 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.36769,-1.99941 | - |

## BOE-B-2026-39861 · 2026-12-02 · Resolución de la Delegación del Gobierno en Andalucía por la que se convoca el levantamiento de actas previas a la ocupación de determinadas fincas afectadas por para la instalación fotovoltaica "PFV Volateo Solar", de 138,23 MW de potencia instalada, y su infraestructura de evacuación, ubicados en los términos municipales de Antequera, Campillos, Valle de Abdalajís y Álora, en la provincia de Málaga. (PFot-188).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39861 · https://www.boe.es/boe/dias/2026/12/02/pdfs/BOE-B-2026-39861.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39588 · 2026-11-30 · Anuncio de la Delegación Especial de Economía y Hacienda de la Comunidad Valenciana-Valencia (Unidad de Patrimonio del Estado), en relación con el expediente de venta de un inmueble patrimonial de la Administración General del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39588 · https://www.boe.es/boe/dias/2026/11/30/pdfs/BOE-B-2026-39588.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39589 · 2026-11-30 · Anuncio de la Delegación Especial de Economía y Hacienda de la Comunidad Valenciana-Valencia (Unidad de Patrimonio del Estado), en relación con el expediente de venta de un inmueble patrimonial de la Administración General del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39589 · https://www.boe.es/boe/dias/2026/11/30/pdfs/BOE-B-2026-39589.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39590 · 2026-11-30 · Anuncio de la Delegación Especial de Economía y Hacienda de la Comunidad Valenciana-Valencia (Unidad de Patrimonio del Estado), en relación con el expediente de venta de un inmueble patrimonial de la Administración General del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39590 · https://www.boe.es/boe/dias/2026/11/30/pdfs/BOE-B-2026-39590.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39591 · 2026-11-30 · Anuncio de la Delegación Especial de Economía y Hacienda en La Rioja, de inicio de expediente de investigación patrimonial de una finca rústica sita en el término municipal de Calahorra (La Rioja).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39591 · https://www.boe.es/boe/dias/2026/11/30/pdfs/BOE-B-2026-39591.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39171 · 2026-11-27 · Anuncio de la Confederación Hidrográfica del Guadalquivir de inicio de procedimiento para el deslinde de los terrenos sitos en referencia catastral 41007A002001950000BW del t.m. de La Algaba (Sevilla).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39171 · https://www.boe.es/boe/dias/2026/11/27/pdfs/BOE-B-2026-39171.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39183 · 2026-11-27 · Anuncio de los Servicios Territoriales del Departamento de Territorio, Vivienda y Transición Ecológica en Lleida, por el que se somete a información pública la solicitud de declaración de utilidad pública del proyecto del parque eólico denominado PE Conca de Barberà II, de 45 MW, sobre terreno en suelo no urbanizable, en los términos municipales de Ribera d'Ondara y Talavera, en la comarca de La Segarra (exp. FUE-2020-01813435).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39183 · https://www.boe.es/boe/dias/2026/11/27/pdfs/BOE-B-2026-39183.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39048 · 2026-11-26 · Anuncio de la Confederación Hidrográfica del Guadalquivir sobre el inicio del procedimiento para el otorgamiento de concesión demanial de aprovechamiento de terrenos e instalaciones para camping, mediante régimen de concurrencia, sito en los tt.mm. de Albolote y Atarfe (Granada). Exp. SAP-2024-AYC-161.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39048 · https://www.boe.es/boe/dias/2026/11/26/pdfs/BOE-B-2026-39048.pdf
(sin referencias catastrales en el texto; revisar el anuncio)
