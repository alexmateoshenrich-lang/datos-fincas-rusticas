# Datos recogidos el 2026-12-14 21:23 UTC
Anuncios BOE con fincas: 6 · parcelas consultadas: 120
Fuentes: API BOE (ultimos 14 dias) + Catastro (datos no protegidos) + WMS ocupacion del suelo.
Estado de los servicios (errores = fallos de red/servidor durante esta ejecucion):
- BOE-API: 0 errores · OK
- BOE-texto: 0 errores · OK
- BOE-pdf: 0 errores · OK
- Catastro-DNPRC: 3 errores · ejemplo: https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCallejero.asmx/Consulta_DNPRC {'Provincia': '', 'Municipio': '', 'RC': '25178A00300180'} -> ConnectionError(ProtocolError('Connection aborted.', RemoteDisconnected('Remote end closed connection without response')))
- Catastro-coord: 5 errores · ejemplo: http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '25178A00300180'} -> HTTP 500
- Catastro-INSPIRE: 0 errores · OK
- WMS-capacidades: 0 errores · OK
- WMS-info: 0 errores · OK

Importante: 'clase_catastro' sale del cultivo catastral por superficie (monte si >=60% monte/arbolado/matorral).
La ocupacion del suelo (WMS) es una segunda fuente: compararla con el cultivo catastral para el semaforo.

## BOE-B-2026-40905 · 2026-12-14 · Anuncio de los Servicios Territoriales del Departamento de Territorio, Vivienda y Transición Ecológica en Lleida, por el que se somete a información pública la solicitud de declaración de utilidad pública del proyecto del parque eólico denominado PE Conca de Barberà III, de 45 MW, sobre terreno en suelo no urbanizable, en los términos municipales de Montoliu de Segarra y Talavera, en la comarca de La Segarra, y Llorac, en la comarca de La Conca de Barberà (exp. FUE-2020-01814439).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-40905 · https://www.boe.es/boe/dias/2026/12/14/pdfs/BOE-B-2026-40905.pdf
- Parcelas colindantes verificadas con cartografia: 57 parcelas, 94.86 ha: 25178A00300180, 25178A00300181, 25178A00300194, 25178A00300195, 25178A00300196, 25178A00300197, 25178A00300198, 25178A00300199, 25178A00300201, 25178A00300202, 25178A00300203, 25178A00300207, 25178A00300208, 25178A00300209, 25178A00300210, 25178A00300213, 25178A00300214, 25178A00300215, 25178A00300216, 25178A00300218, 25178A00300219, 25178A00300220, 25178A00300221, 25178A00300222, 25178A00300223, 25178A00300224, 25178A00300225, 25178A00300226, 25178A00300227, 25178A00300228, 25178A00300230, 25178A00300231, 25178A00300232, 25178A00300235, 25178A00300236, 25178A00300237, 25178A00300238, 25178A00300239, 25178A00300240, 25178A00300242, 25178A00300243, 25178A00300244, 25178A00300246, 25178A00300247, 25178A00300248, 25178A00300249, 25178A00300260, 25178A00300261, 25178A00300262, 25178A00300337, 25178A00309015, 25178A00309016, 25178A00309017, 25178A00309018, 25178A00309019, 25178A00309020, 25178A00309022
- Parcelas colindantes verificadas con cartografia: 14 parcelas, 23.06 ha: 25269A00100111, 25269A00100112, 25269A00100159, 25269A00100160, 25269A00100161, 25269A00100164, 25269A00100165, 25269A00100166, 25269A00100167, 25269A00100168, 25269A00100169, 25269A00100170, 25269A00109011, 25269A00109015
- Parcelas colindantes verificadas con cartografia: 3 parcelas, 14.1 ha: 25269A00200008, 25269A00200010, 25269A00200011
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 0.05 ha: 25269A00200004, 25269A00200006
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 25178A00300180 | MONTOLIU DE SEGARRA (LLEIDA) | 3/180 | 1.193 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57822,1.28996 | - |
| 25178A00300181 | MONTOLIU DE SEGARRA (LLEIDA) | 3/181 | 3.915 | monte (82% monte) | MONTE BAJO | 0 | 41.57823,1.28844 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.9d44c00b-5926-49a3-94cf-71ae1ea48493","geometry":{"type":"Polyg |
| 25178A00300194 | MONTOLIU DE SEGARRA (LLEIDA) | 3/194 | 1.438 | monte (100% monte) | MONTE BAJO | 0 | 41.57650,1.28776 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.9ba6131c-9515-4aa1-830b-8c9a9754cb01","geometry":{"type":"Polyg |
| 25178A00300195 | MONTOLIU DE SEGARRA (LLEIDA) | 3/195 | 3.756 | no_monte (44% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57533,1.28841 | - |
| 25178A00300196 | MONTOLIU DE SEGARRA (LLEIDA) | 3/196 | 1.623 | monte (100% monte) | MONTE BAJO | 0 | 41.57631,1.28929 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.50908f9f-50e5-486a-b332-ea8c52461325","geometry":{"type":"Polyg |
| 25178A00300197 | MONTOLIU DE SEGARRA (LLEIDA) | 3/197 | 1.406 | monte (100% monte) | MONTE BAJO | 0 | 41.57690,1.28989 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.8b254448-9dbb-40b7-86f5-0b757bf42cdb","geometry":{"type":"Polyg |
| 25178A00300198 | MONTOLIU DE SEGARRA (LLEIDA) | 3/198 | 0.469 | monte (100% monte) | MONTE BAJO | 0 | 41.57611,1.29084 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.cef9045c-1e38-4711-b6b9-d4488f151d80","geometry":{"type":"Polyg |
| 25178A00300199 | MONTOLIU DE SEGARRA (LLEIDA) | 3/199 | 1.012 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57685,1.29123 | - |
| 25178A00300201 | MONTOLIU DE SEGARRA (LLEIDA) | 3/201 | 2.155 | monte (75% monte) | MONTE BAJO | 0 | 41.57546,1.29108 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.a48c695e-da88-427b-85c8-a41a3bcaf019","geometry":{"type":"Polyg |
| 25178A00300202 | MONTOLIU DE SEGARRA (LLEIDA) | 3/202 | 2.681 | no_monte (39% monte) | MONTE BAJO | 0 | 41.57587,1.29269 | - |
| 25178A00300203 | MONTOLIU DE SEGARRA (LLEIDA) | 3/203 | 3.968 | no_monte (41% monte) | LABOR -TIERRA ARABLE | 0 | 41.57569,1.29420 | - |
| 25178A00300207 | MONTOLIU DE SEGARRA (LLEIDA) | 3/207 | 2.004 | no_monte (54% monte) | MONTE BAJO | 0 | 41.57484,1.29429 | - |
| 25178A00300208 | MONTOLIU DE SEGARRA (LLEIDA) | 3/208 | 1.296 | no_monte (43% monte) | LABOR -TIERRA ARABLE | 0 | 41.57452,1.29545 | - |
| 25178A00300209 | MONTOLIU DE SEGARRA (LLEIDA) | 3/209 | 1.136 | no_monte (49% monte) | LABOR -TIERRA ARABLE | 0 | 41.57435,1.29631 | - |
| 25178A00300210 | MONTOLIU DE SEGARRA (LLEIDA) | 3/210 | 1.741 | no_monte (33% monte) | LABOR -TIERRA ARABLE | 0 | 41.57477,1.29718 | - |
| 25178A00300213 | MONTOLIU DE SEGARRA (LLEIDA) | 3/213 | 0.556 | monte (100% monte) | MONTE BAJO | 0 | 41.57305,1.29963 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.4dcc0c17-f70d-4d02-8ba4-f52132f716f4","geometry":{"type":"Polyg |
| 25178A00300214 | MONTOLIU DE SEGARRA (LLEIDA) | 3/214 | 0.791 | monte (100% monte) | MONTE BAJO | 0 | 41.57215,1.29987 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.22850eec-d49e-413b-819f-e40271371f10","geometry":{"type":"Polyg |
| 25178A00300215 | MONTOLIU DE SEGARRA (LLEIDA) | 3/215 | 1.646 | monte (100% monte) | MONTE BAJO | 0 | 41.57187,1.30085 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.d801796a-2785-4577-ba28-0dd87fd5e6e4","geometry":{"type":"Polyg |
| 25178A00300216 | MONTOLIU DE SEGARRA (LLEIDA) | 3/216 | 4.025 | no_monte (26% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57377,1.29930 | - |
| 25178A00300218 | MONTOLIU DE SEGARRA (LLEIDA) | 3/218 | 0.755 | monte (100% monte) | MONTE BAJO | 0 | 41.57220,1.30164 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.4ca97675-66e3-4f74-9685-aa1c60520107","geometry":{"type":"Polyg |
| 25178A00300219 | MONTOLIU DE SEGARRA (LLEIDA) | 3/219 | 6.221 | monte (87% monte) | MONTE BAJO | 0 | 41.57299,1.30333 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.fed7824a-304f-41c4-a9c4-f76b024422cd","geometry":{"type":"Polyg |
| 25178A00300220 | MONTOLIU DE SEGARRA (LLEIDA) | 3/220 | 0.343 | monte (100% monte) | MONTE BAJO | 0 | 41.57137,1.30387 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.fe785d3c-10b6-4408-8e04-f9f2311e2b78","geometry":{"type":"Polyg |
| 25178A00300221 | MONTOLIU DE SEGARRA (LLEIDA) | 3/221 | 0.661 | monte (100% monte) | MONTE BAJO | 0 | 41.57146,1.30303 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.63eecda1-4e1d-4b26-bbab-032b3a7ce1b4","geometry":{"type":"Polyg |
| 25178A00300222 | MONTOLIU DE SEGARRA (LLEIDA) | 3/222 | 0.027 | monte (100% monte) | MONTE BAJO | 0 | 41.57085,1.30287 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.063489e8-f05e-4a7b-9774-3146301b3eda","geometry":{"type":"Polyg |
| 25178A00300223 | MONTOLIU DE SEGARRA (LLEIDA) | 3/223 | 0.56 | monte (100% monte) | MONTE BAJO | 0 | 41.57093,1.30223 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.facb1c28-66ac-4aa6-ba9b-390f8fbde049","geometry":{"type":"Polyg |
| 25178A00300224 | MONTOLIU DE SEGARRA (LLEIDA) | 3/224 | 4.498 | no_monte (46% monte) | LABOR O LABRADÍO SECANO | 0 | 41.56891,1.29966 | - |
| 25178A00300225 | MONTOLIU DE SEGARRA (LLEIDA) | 3/225 | 0.096 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.56973,1.29982 | - |
| 25178A00300226 | MONTOLIU DE SEGARRA (LLEIDA) | 3/226 | 2.001 | no_monte (13% monte) | LABOR -TIERRA ARABLE | 0 | 41.57058,1.30054 | - |
| 25178A00300227 | MONTOLIU DE SEGARRA (LLEIDA) | 3/227 | 2.217 | no_monte (8% monte) | LABOR -TIERRA ARABLE | 0 | 41.57121,1.29951 | - |
| 25178A00300228 | MONTOLIU DE SEGARRA (LLEIDA) | 3/228 | 0.394 | no_monte (0% monte) | PINO CARRASCO (PINUS HALEPENSIS) | 0 | 41.56952,1.29939 | - |
| 25178A00300230 | MONTOLIU DE SEGARRA (LLEIDA) | 3/230 | 0.476 | no_monte (44% monte) | LABOR -TIERRA ARABLE | 0 | 41.56971,1.29845 | - |
| 25178A00300231 | MONTOLIU DE SEGARRA (LLEIDA) | 3/231 | 1.949 | no_monte (19% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57042,1.29748 | - |
| 25178A00300232 | MONTOLIU DE SEGARRA (LLEIDA) | 3/232 | 3.806 | monte (98% monte) | MONTE BAJO | 0 | 41.57183,1.29793 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.d41bde3b-3cc7-44e3-b4dd-9c1b52ce9d62","geometry":{"type":"Polyg |
| 25178A00300235 | MONTOLIU DE SEGARRA (LLEIDA) | 3/235 | 1.281 | monte (100% monte) | MONTE BAJO | 0 | 41.56894,1.29760 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.42376933-c2b6-4035-a8f5-447de7d0dde6","geometry":{"type":"Polyg |
| 25178A00300236 | MONTOLIU DE SEGARRA (LLEIDA) | 3/236 | 2.196 | monte (60% monte) | MONTE BAJO | 0 | 41.56852,1.29639 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.017c5122-55f1-4063-8109-b619b2f8d1fb","geometry":{"type":"Polyg |
| 25178A00300237 | MONTOLIU DE SEGARRA (LLEIDA) | 3/237 | 0.135 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.56954,1.29618 | - |
| 25178A00300238 | MONTOLIU DE SEGARRA (LLEIDA) | 3/238 | 2.146 | no_monte (16% monte) | LABOR -TIERRA ARABLE | 0 | 41.57087,1.29587 | - |
| 25178A00300239 | MONTOLIU DE SEGARRA (LLEIDA) | 3/239 | 1.249 | no_monte (5% monte) | LABOR -TIERRA ARABLE | 0 | 41.57221,1.29587 | - |
| 25178A00300240 | MONTOLIU DE SEGARRA (LLEIDA) | 3/240 | 3.356 | no_monte (23% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57310,1.29640 | - |
| 25178A00300242 | MONTOLIU DE SEGARRA (LLEIDA) | 3/242 | 2.439 | no_monte (27% monte) | LABOR -TIERRA ARABLE | 0 | 41.57306,1.29351 | - |
| 25178A00300243 | MONTOLIU DE SEGARRA (LLEIDA) | 3/243 | 0.901 | no_monte (36% monte) | LABOR -TIERRA ARABLE | 0 | 41.57221,1.29448 | - |
| 25178A00300244 | MONTOLIU DE SEGARRA (LLEIDA) | 3/244 | 6.295 | monte (65% monte) | MONTE BAJO | 0 | 41.57101,1.29374 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.e35071b9-8259-4ad3-93ce-079ce34b0e5c","geometry":{"type":"Polyg |
| 25178A00300246 | MONTOLIU DE SEGARRA (LLEIDA) | 3/246 | 1.823 | no_monte (48% monte) | LABOR -TIERRA ARABLE | 0 | 41.56821,1.29511 | - |
| 25178A00300247 | MONTOLIU DE SEGARRA (LLEIDA) | 3/247 | 0.8 | monte (100% monte) | MONTE BAJO | 0 | 41.56918,1.29403 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.dfca13a7-8a98-4c7d-acd7-f787c5e6db5d","geometry":{"type":"Polyg |
| 25178A00300248 | MONTOLIU DE SEGARRA (LLEIDA) | 3/248 | 1.021 | monte (100% monte) | MONTE BAJO | 0 | 41.56825,1.29401 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.1a32a574-f2a8-4802-8482-3c9281d1e784","geometry":{"type":"Polyg |
| 25178A00300249 | MONTOLIU DE SEGARRA (LLEIDA) | 3/249 | 0.288 | monte (100% monte) | MONTE BAJO | 0 | 41.56744,1.29404 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.b2e5f349-b400-476b-acaf-f9aafec930fe","geometry":{"type":"Polyg |
| 25178A00300260 | MONTOLIU DE SEGARRA (LLEIDA) | 3/260 | 0.836 | monte (68% monte) | MONTE BAJO | 0 | 41.57228,1.29149 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.741e7295-5ff7-4d20-bd8f-5c5c31fef2fa","geometry":{"type":"Polyg |
| 25178A00300261 | MONTOLIU DE SEGARRA (LLEIDA) | 3/261 | 2.156 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57334,1.29163 | - |
| 25178A00300262 | MONTOLIU DE SEGARRA (LLEIDA) | 3/262 | 5.166 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57432,1.28961 | - |
| 25178A00300337 | MONTOLIU DE SEGARRA (LLEIDA) | 3/337 | 0.066 | monte (100% monte) | MONTE BAJO | 0 | 41.57289,1.29886 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.379f3585-2e0c-46ec-a69c-16d30126b9f1","geometry":{"type":"Polyg |
| 25178A00309015 | MONTOLIU DE SEGARRA (LLEIDA) | 3/9015 | 0.537 | no_monte (0% monte) | IMPRODUCTIVO | 0 | 41.56987,1.29774 | - |
| 25178A00309016 | MONTOLIU DE SEGARRA (LLEIDA) | 3/9016 | 0.063 | no_monte (0% monte) | IMPRODUCTIVO | 0 | 41.57169,1.30306 | - |
| 25178A00309017 | MONTOLIU DE SEGARRA (LLEIDA) | 3/9017 | 0.071 | no_monte (0% monte) | IMPRODUCTIVO | 0 | 41.57286,1.30078 | - |
| 25178A00309018 | MONTOLIU DE SEGARRA (LLEIDA) | 3/9018 | 0.559 | no_monte (0% monte) | IMPRODUCTIVO | 0 | 41.57289,1.29872 | - |
| 25178A00309019 | MONTOLIU DE SEGARRA (LLEIDA) | 3/9019 | 0.354 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 41.57818,1.28565 | - |
| 25178A00309020 | MONTOLIU DE SEGARRA (LLEIDA) | 3/9020 | 0.271 | no_monte (0% monte) | IMPRODUCTIVO | 0 | 41.57528,1.29030 | - |
| 25178A00309022 | MONTOLIU DE SEGARRA (LLEIDA) | 3/9022 | 0.04 | no_monte (0% monte) | IMPRODUCTIVO | 0 | 41.57137,1.30351 | - |
| 25269A00100111 | TALAVERA (LLEIDA) | 1/111 | 2.267 | no_monte (28% monte) | LABOR -TIERRA ARABLE | 0 | 41.58694,1.32381 | - |
| 25269A00100112 | TALAVERA (LLEIDA) | 1/112 | 2.372 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58651,1.32595 | - |
| 25269A00100159 | TALAVERA (LLEIDA) | 1/159 | 5.278 | no_monte (8% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58484,1.32502 | - |
| 25269A00100160 | TALAVERA (LLEIDA) | 1/160 | 1.509 | no_monte (6% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58497,1.32357 | - |
| 25269A00100161 | TALAVERA (LLEIDA) | 1/161 | 0.035 | no_monte (5% monte) | LABOR -TIERRA ARABLE | 2 | 41.58558,1.32199 | - |
| 25269A00100164 | TALAVERA (LLEIDA) | 1/164 | 1.172 | no_monte (45% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58448,1.32154 | - |
| 25269A00100165 | TALAVERA (LLEIDA) | 1/165 | 1.1 | no_monte (13% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58378,1.32715 | - |
| 25269A00100166 | TALAVERA (LLEIDA) | 1/166 | 0.164 | monte (100% monte) | MONTE BAJO | 0 | 41.58302,1.32699 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.970cce91-5984-4d62-8442-78461b756c2e","geometry":{"type":"Polyg |
| 25269A00100167 | TALAVERA (LLEIDA) | 1/167 | 3.43 | no_monte (5% monte) | LABOR -TIERRA ARABLE | 0 | 41.58389,1.32840 | - |
| 25269A00100168 | TALAVERA (LLEIDA) | 1/168 | 4.781 | no_monte (11% monte) | LABOR -TIERRA ARABLE | 0 | 41.58297,1.33018 | - |
| 25269A00100169 | TALAVERA (LLEIDA) | 1/169 | 0.289 | no_monte (17% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58202,1.33140 | - |
| 25269A00100170 | TALAVERA (LLEIDA) | 1/170 | 0.033 | no_monte (0% monte) | IMPRODUCTIVO | 1 | 41.58192,1.33189 | - |
| 25269A00109011 | TALAVERA (LLEIDA) | 1/9011 | 0.248 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 41.58383,1.32233 | - |
| 25269A00109015 | TALAVERA (LLEIDA) | 1/9015 | 0.386 | no_monte (0% monte) | IMPRODUCTIVO | 0 | 41.58227,1.32854 | - |
| 25269A00200001 | TALAVERA (LLEIDA) | 2/1 | 0.008 | no_monte (15% monte) | LABOR O LABRADÍO SECANO | 1 | 41.57239,1.30575 | - |
| 25269A00200003 | TALAVERA (LLEIDA) | 2/3 | 0.012 | no_monte (21% monte) | LABOR -TIERRA ARABLE | 1 | 41.57093,1.31049 | - |
| 25269A00200004 | TALAVERA (LLEIDA) | 2/4 | 0.025 | no_monte (0% monte) | IMPRODUCTIVO | 3 | 41.57228,1.30878 | - |
| 25269A00200006 | TALAVERA (LLEIDA) | 2/6 | 0.025 | no_monte (8% monte) | LABOR O LABRADÍO SECANO | 1 | 41.57394,1.30877 | - |
| 25269A00200007 | TALAVERA (LLEIDA) | 2/7 | 24.227 | no_monte (34% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57563,1.31292 | - |
| 25269A00200008 | TALAVERA (LLEIDA) | 2/8 | 3.623 | no_monte (24% monte) | LABOR -TIERRA ARABLE | 0 | 41.57294,1.31401 | - |
| 25269A00200009 | TALAVERA (LLEIDA) | 2/9 | 10.645 | no_monte (5% monte) | LABOR -TIERRA ARABLE | 0 | 41.57042,1.31357 | - |
| 25269A00200010 | TALAVERA (LLEIDA) | 2/10 | 8.768 | no_monte (24% monte) | LABOR -TIERRA ARABLE | 0 | 41.57145,1.31609 | - |
| 25269A00200011 | TALAVERA (LLEIDA) | 2/11 | 1.707 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57336,1.31651 | - |
| 25269A00200012 | TALAVERA (LLEIDA) | 2/12 | 1.024 | no_monte (43% monte) | LABOR -TIERRA ARABLE | 0 | 41.57382,1.31776 | - |
| 25269A00200013 | TALAVERA (LLEIDA) | 2/13 | 1.539 | no_monte (18% monte) | LABOR -TIERRA ARABLE | 0 | 41.57479,1.31856 | - |
| 25269A00200016 | TALAVERA (LLEIDA) | 2/16 | 4.373 | monte (91% monte) | PINAR MADERABLE | 0 | 41.57708,1.31766 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.5bc6a927-f33b-4005-9d65-7ce6b9207449","geometry":{"type":"Polyg |
| 25269A00200017 | TALAVERA (LLEIDA) | 2/17 | 3.72 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57882,1.31720 | - |
| 25269A00200021 | TALAVERA (LLEIDA) | 2/21 | 2.63 | no_monte (13% monte) | PINO CARRASCO (PINUS HALEPENSIS) | 0 | 41.58204,1.31769 | - |
| 25269A00200022 | TALAVERA (LLEIDA) | 2/22 | 0.384 | no_monte (18% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57999,1.31694 | - |
| 25269A00200023 | TALAVERA (LLEIDA) | 2/23 | 0.059 | no_monte (16% monte) | LABOR -TIERRA ARABLE | 1 | 41.58221,1.31845 | - |
| 25269A00200024 | TALAVERA (LLEIDA) | 2/24 | 0.829 | no_monte (28% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58197,1.31959 | - |
| 25269A00200025 | TALAVERA (LLEIDA) | 2/25 | 0.327 | monte (100% monte) | MONTE BAJO | 0 | 41.58274,1.31904 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.ae9217bc-1431-4efe-bd99-65767c1e953a","geometry":{"type":"Polyg |
| 25269A00200026 | TALAVERA (LLEIDA) | 2/26 | 0.42 | monte (100% monte) | MONTE BAJO | 0 | 41.58283,1.31951 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.24fd13f9-9a9a-4438-bc78-1cc5eb13c648","geometry":{"type":"Polyg |
| 25269A00200027 | TALAVERA (LLEIDA) | 2/27 | 0.687 | monte (100% monte) | MONTE BAJO | 0 | 41.58262,1.32015 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.a135f912-8cd9-4c38-abe7-e033b41e0d27","geometry":{"type":"Polyg |
| 25269A00200028 | TALAVERA (LLEIDA) | 2/28 | 4.511 | no_monte (39% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58238,1.32129 | - |
| 25269A00200029 | TALAVERA (LLEIDA) | 2/29 | 0.141 | monte (100% monte) | MONTE BAJO | 0 | 41.58390,1.32027 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.5a8414f3-b233-450d-a5eb-9cad3b5e2d09","geometry":{"type":"Polyg |
| 25269A00200030 | TALAVERA (LLEIDA) | 2/30 | 0.235 | monte (97% monte) | MONTE BAJO | 0 | 41.58366,1.32176 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.b34c3830-1f65-4e6c-98f6-bb1c31d0a49f","geometry":{"type":"Polyg |
| 25269A00200031 | TALAVERA (LLEIDA) | 2/31 | 0.139 | monte (100% monte) | PINAR MADERABLE | 0 | 41.58371,1.32265 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.723e442e-bda0-49fc-a760-8bc1a5179a2e","geometry":{"type":"Polyg |
| 25269A00200032 | TALAVERA (LLEIDA) | 2/32 | 0.036 | monte (100% monte) | PINAR MADERABLE | 0 | 41.58366,1.32318 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.142ee309-4fef-4da9-a5b1-34cbe6a29e1e","geometry":{"type":"Polyg |
| 25269A00200042 | TALAVERA (LLEIDA) | 2/42 | 0.321 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57775,1.31945 | - |
| 25269A00200046 | TALAVERA (LLEIDA) | 2/46 | 2.848 | no_monte (6% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57697,1.32002 | - |
| 25269A00200047 | TALAVERA (LLEIDA) | 2/47 | 0.277 | monte (100% monte) | PINAR MADERABLE | 0 | 41.57573,1.31938 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.6fdf7309-4641-41a3-8a60-baea3b8a6ec7","geometry":{"type":"Polyg |
| 25269A00200048 | TALAVERA (LLEIDA) | 2/48 | 2.844 | no_monte (29% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57498,1.32102 | - |
| 25269A00200053 | TALAVERA (LLEIDA) | 2/53 | 4.985 | no_monte (13% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57045,1.31839 | - |
| 25269A00200061 | TALAVERA (LLEIDA) | 2/61 | 3.638 | no_monte (5% monte) | LABOR -TIERRA ARABLE | 0 | 41.56899,1.32507 | - |
| 25269A00200062 | TALAVERA (LLEIDA) | 2/62 | 4.658 | no_monte (27% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57125,1.32583 | - |
| 25269A00200063 | TALAVERA (LLEIDA) | 2/63 | 2.271 | no_monte (4% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57031,1.32747 | - |
| 25269A00200064 | TALAVERA (LLEIDA) | 2/64 | 0.478 | monte (100% monte) | MONTE BAJO | 0 | 41.57012,1.32814 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.512a911d-75fe-45ce-8673-37bd8d435d87","geometry":{"type":"Polyg |
| 25269A00200067 | TALAVERA (LLEIDA) | 2/67 | 1.86 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57114,1.32900 | - |
| 25269A00200068 | TALAVERA (LLEIDA) | 2/68 | 1.48 | monte (67% monte) | PINAR MADERABLE | 0 | 41.57225,1.32878 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.3a0e5794-b3dd-41e7-86fb-9e39bd7739c1","geometry":{"type":"Polyg |
| 25269A00200069 | TALAVERA (LLEIDA) | 2/69 | 1.391 | no_monte (31% monte) | LABOR -TIERRA ARABLE | 0 | 41.57245,1.32741 | - |
| 25269A00200070 | TALAVERA (LLEIDA) | 2/70 | 1.04 | no_monte (29% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57325,1.32928 | - |
| 25269A00200071 | TALAVERA (LLEIDA) | 2/71 | 4.792 | no_monte (38% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57296,1.33063 | - |
| 25269A00200072 | TALAVERA (LLEIDA) | 2/72 | 0.069 | monte (100% monte) | MONTE BAJO | 0 | 41.57426,1.32980 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.1c89f477-1947-418b-b915-1d1b3bbba011","geometry":{"type":"Polyg |
| 25269A00200073 | TALAVERA (LLEIDA) | 2/73 | 0.015 | no_monte (7% monte) | LABOR O LABRADÍO SECANO | 1 | 41.57534,1.33105 | - |
| 25269A00200074 | TALAVERA (LLEIDA) | 2/74 | 5.764 | no_monte (7% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57457,1.32857 | - |
| 25269A00200083 | TALAVERA (LLEIDA) | 2/83 | 2.232 | no_monte (15% monte) | LABOR -TIERRA ARABLE | 0 | 41.57598,1.32332 | - |
| 25269A00200084 | TALAVERA (LLEIDA) | 2/84 | 2.675 | no_monte (27% monte) | LABOR -TIERRA ARABLE | 0 | 41.57578,1.32161 | - |
| 25269A00200085 | TALAVERA (LLEIDA) | 2/85 | 0.321 | no_monte (31% monte) | LABOR O LABRADÍO SECANO | 0 | 41.57679,1.32287 | - |
| 25269A00200088 | TALAVERA (LLEIDA) | 2/88 | 0.097 | monte (100% monte) | MONTE BAJO | 0 | 41.57629,1.32486 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.aa13af59-a3ea-4b80-93c2-b4c28f107951","geometry":{"type":"Polyg |
| 25269A00200089 | TALAVERA (LLEIDA) | 2/89 | 0.454 | monte (100% monte) | MONTE BAJO | 0 | 41.57656,1.32736 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.e5f667fe-f93d-40c8-a40b-e977f44541e1","geometry":{"type":"Polyg |
| 25269A00200094 | TALAVERA (LLEIDA) | 2/94 | 3.842 | no_monte (2% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58129,1.32407 | - |
| 25269A00200095 | TALAVERA (LLEIDA) | 2/95 | 12.074 | no_monte (5% monte) | LABOR O LABRADÍO SECANO | 0 | 41.58080,1.32605 | - |

## BOE-B-2026-40564 · 2026-12-11 · Corrección de errores de la Resolución de la Delegación del Gobierno en Aragón por la que se convoca el levantamiento de actas previas a la ocupación de las fincas afectadas por el proyecto PEol-253, que comprende la línea eléctrica a 400kV para la evacuación de la instalación eólica Cabezuelas, en los términos municipales de Bordalba, Embid de Ariza, Bubierca, Castejón de las Armas, Ateca y Terrer en la provincia de Zaragoza.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-40564 · https://www.boe.es/boe/dias/2026/12/11/pdfs/BOE-B-2026-40564.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-40599 · 2026-12-11 · Resolución de 3 de noviembre de 2026, de la Dirección General de Transición Energética y Economía Circular por la que se convoca para el levantamiento de Actas Previas a la Ocupación de las fincas afectadas por el proyecto de una aéreo-subterránea de 66kV de doble circuito entre la línea Tres Cantos-Venteros- El Águila de 66kV y la subestación ST Fuente Hito (ISE274), en los términos municipales de San Sebastián de los Reyes y Alcobendas. EXE 07/26.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-40599 · https://www.boe.es/boe/dias/2026/12/11/pdfs/BOE-B-2026-40599.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39968 · 2026-12-03 · Anuncio de la Confederación Hidrográfica del Guadalquivir por el que se somete a información pública la solicitud de aprovechamiento de pastos en el Dominio Público Hidráulico del Embalse de Siles, en ambas márgenes (parte de la parcela 23082A005006300000ZS), término municipal de Siles (Jaén). Referencia: 23094-1859-2026-04.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39968 · https://www.boe.es/boe/dias/2026/12/03/pdfs/BOE-B-2026-39968.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39859 · 2026-12-02 · Resolución de la Delegación del Gobierno en Aragón por la que se convoca el levantamiento de actas previas a la ocupación de las fincas afectadas por el proyecto PEol-253, que comprende la línea eléctrica a 400kV para la evacuación de la instalación eólica Cabezuelas, en los términos municipales de Bordalba, Embid de Ariza, Bubierca, Castejón de las Armas, Ateca y Terrer en la provincia de Zaragoza.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39859 · https://www.boe.es/boe/dias/2026/12/02/pdfs/BOE-B-2026-39859.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-39861 · 2026-12-02 · Resolución de la Delegación del Gobierno en Andalucía por la que se convoca el levantamiento de actas previas a la ocupación de determinadas fincas afectadas por para la instalación fotovoltaica "PFV Volateo Solar", de 138,23 MW de potencia instalada, y su infraestructura de evacuación, ubicados en los términos municipales de Antequera, Campillos, Valle de Abdalajís y Álora, en la provincia de Málaga. (PFot-188).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-39861 · https://www.boe.es/boe/dias/2026/12/02/pdfs/BOE-B-2026-39861.pdf
(sin referencias catastrales en el texto; revisar el anuncio)
