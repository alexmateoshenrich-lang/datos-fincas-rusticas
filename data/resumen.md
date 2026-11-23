# Datos recogidos el 2026-11-23 15:08 UTC
Anuncios BOE con fincas: 9 · parcelas consultadas: 21
Fuentes: API BOE (ultimos 14 dias) + Catastro (datos no protegidos) + WMS ocupacion del suelo.
Estado de los servicios (errores = fallos de red/servidor durante esta ejecucion):
- BOE-API: 0 errores · OK
- BOE-texto: 0 errores · OK
- BOE-pdf: 0 errores · OK
- Catastro-DNPRC: 0 errores · OK
- Catastro-coord: 5 errores · ejemplo: https://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR {'SRS': 'EPSG:4326', 'RC': '46251A01500699'} -> HTTP 500
- Catastro-INSPIRE: 0 errores · OK
- WMS-capacidades: 0 errores · OK
- WMS-info: 0 errores · OK

Importante: 'clase_catastro' sale del cultivo catastral por superficie (monte si >=60% monte/arbolado/matorral).
La ocupacion del suelo (WMS) es una segunda fuente: compararla con el cultivo catastral para el semaforo.

## BOE-B-2026-38030 · 2026-11-19 · Anuncio de la Delegación Especial de Economía y Hacienda de la Comunidad Valenciana-Valencia (Unidad de Patrimonio del Estado), en relación con el expediente de venta de un inmueble patrimonial de la Administración General del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-38030 · https://www.boe.es/boe/dias/2026/11/19/pdfs/BOE-B-2026-38030.pdf
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 46251A015006990000TQ | UTIEL (VALENCIA) | 15/699 | 0.095 | no_monte (0% monte) | LABOR -TIERRA ARABLE | 0 | 39.61501,-1.24779 | - |

## BOE-B-2026-38031 · 2026-11-19 · Anuncio de la Delegación Especial de Economía y Hacienda de la Comunidad Valenciana-Valencia (Unidad de Patrimonio del Estado), en relación con el expediente de venta de un inmueble patrimonial de la Administración General del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-38031 · https://www.boe.es/boe/dias/2026/11/19/pdfs/BOE-B-2026-38031.pdf
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 46113A011000540000RA | CHIVA (VALENCIA) | 11/54 | 0.171 | no_monte (24% monte) | VIÑEDO VINIFICACION | 0 | 39.48375,-0.69901 | - |

## BOE-B-2026-38032 · 2026-11-19 · Anuncio de la Delegación Especial de Economía y Hacienda de la Comunidad Valenciana-Valencia (Unidad de Patrimonio del Estado), en relación con el expediente de venta de un inmueble patrimonial de la Administración General del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-38032 · https://www.boe.es/boe/dias/2026/11/19/pdfs/BOE-B-2026-38032.pdf
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 46222A011000990000JO | SAGUNTO / SAGUNT (VALENCIA) | 11/99 | 0.383 | no_monte (0% monte) | ALMENDRO SECANO | 0 | 39.79601,-0.32256 | - |

## BOE-B-2026-38033 · 2026-11-19 · Anuncio de la Delegación Especial de Economía y Hacienda de la Comunidad Valenciana-Valencia (Unidad de Patrimonio del Estado), en relación con el expediente de venta de un inmueble patrimonial de la Administración General del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-38033 · https://www.boe.es/boe/dias/2026/11/19/pdfs/BOE-B-2026-38033.pdf
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 46215A138003480000PS | REQUENA (VALENCIA) | 138/348 | 0.228 | no_monte (0% monte) | LABOR -TIERRA ARABLE | 0 | 39.48254,-1.21832 | - |

## BOE-B-2026-38073 · 2026-11-19 · Resolución de la Dirección General de Transición Energética y Economía Circular por la que se convoca para el levantamiento de Actas Previas a la Ocupación de las fincas afectadas por el proyecto para la instalación de la planta fotovoltaica «PF Viña Flores» y su infraestructura de evacuación; y para la construcción de una línea subterránea de 15 kV y un centro de seccionamiento, ubicadas en los polígonos 17 y 18, en el término municipal de Valdemoro. EXE 06/26.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-38073 · https://www.boe.es/boe/dias/2026/11/19/pdfs/BOE-B-2026-38073.pdf
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 28161A018000400000WJ | VALDEMORO (MADRID) | 18/40 | 7.094 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 40.15970,-3.66290 | - |
| 28161A017000040000WH | VALDEMORO (MADRID) | 17/4 | 18.452 | dudoso (0% monte) | ERIAL A PASTOS | 0 | 40.16204,-3.65896 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.7a65e6ef-d6fd-4669-b1c7-401b9dd504f6","geometry":{"type":"Polyg |

## BOE-B-2026-37672 · 2026-11-16 · Resolución de la Delegación de Economía y Hacienda en Teruel, por la que se anuncia subasta de bienes propiedad del Estado.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-37672 · https://www.boe.es/boe/dias/2026/11/16/pdfs/BOE-B-2026-37672.pdf
(sin referencias catastrales en el texto; revisar el anuncio)

## BOE-B-2026-37018 · 2026-11-12 · Anuncio de la Delegación Territorial de Economía, Hacienda, Fondos Europeos, Universidad, Industria, Energía e Innovación de la Junta de Andalucía en Almería por el que se convoca levantamiento de actas previa a la ocupación de la finca con referencia catastral 04060A045000400000GA afectada por el proyecto denominado "Línea de evacuación 132 kV de la PSFV Tabernas I y PSFV Tabernas II", sito en los términos municipales de Tabernas y de Lucainena de las Torres (Almería). Expediente: LAT 6860.
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-37018 · https://www.boe.es/boe/dias/2026/11/12/pdfs/BOE-B-2026-37018.pdf
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 04060A045000400000GA | LUCAINENA DE LAS TORRES (ALMERÍA) | 45/40 | 6.536 | no_monte (0% monte) | LABOR O LABRADÍO SECANO | 0 | 37.07303,-2.22351 | - |

## BOE-B-2026-36911 · 2026-11-11 · Anuncio de los Servicios Territoriales del Departamento de Territorio, Vivienda y Transición Ecológica en Lleida, por el que se hace pública la convocatoria para la redacción de las actas previas a la ocupación de los bienes y/o derechos afectados por el procedimiento de expropiación derivado de la ejecución del proyecto de la infraestructura de evacuación, líneas soterradas a 25 kV y la LAT subterránea a 25KV, de la planta solar fotovoltaica denominada 22CER, de 4,5 MW, sobre terreno en suelo no urbanizable, en los términos municipales de Les Oluges y Cervera, en la comarca de La Segarra (exp. FUE-2021-02341200).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-36911 · https://www.boe.es/boe/dias/2026/11/11/pdfs/BOE-B-2026-36911.pdf
- Parcelas colindantes verificadas con cartografia: 2 parcelas, 3.61 ha: 25084A00400065, 25084A00409069
- Parcelas colindantes verificadas con cartografia: 3 parcelas, 0.45 ha: 25190A00409010, 25190A00409009, 25190A00409067
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 25190A00409010 | LES OLUGES (LLEIDA) | 4/9010 | 0.065 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 41.68166,1.31187 | - |
| 25190A00409009 | LES OLUGES (LLEIDA) | 4/9009 | 0.249 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 41.68379,1.30840 | - |
| 25190A00409067 | LES OLUGES (LLEIDA) | 4/9067 | 0.131 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 41.68514,1.30495 | - |
| 25084A00400065 | CERVERA (LLEIDA) | 4/65 | 1.596 | monte (98% monte) | MATORRAL | 0 | 41.68148,1.29270 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.bf615edc-bcad-433a-b391-b75ecf59610f","geometry":{"type":"Polyg |
| 25084A00409069 | CERVERA (LLEIDA) | 4/9069 | 2.011 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 41.67962,1.28941 | - |

## BOE-B-2026-36914 · 2026-11-11 · Resolución de la Delegación Territorial de la Consejería Economía, Hacienda y Fondos Europeos y de Universidad, Industria, Energía e Innovación de la Junta de Andalucía en Córdoba, por la que se concede Autorización Administrativa Previa, Autorización Administrativa de Construcción y Declaración, en concreto, de Utilidad Pública, para las instalaciones eléctricas de alta tensión recogidas en el proyecto denominado: Nueva línea de media tensión 15 kV entre el apoyo A553610 y el apoyo A556998 para cierre de las línea denominadas "FTE_PA_2" y "PALMA_RÍO", sito en parajes Ochavillo Bajo, Las Monjas, Casablanca, en los términos municipales de Fuente Palmera y Hornachuelos (Córdoba), y se convoca para el levantamiento de actas previas a la ocupación de las fincas afectadas. (AT 36/20-1).
https://www.boe.es/diario_boe/txt.php?id=BOE-B-2026-36914 · https://www.boe.es/boe/dias/2026/11/11/pdfs/BOE-B-2026-36914.pdf
- Parcelas colindantes verificadas con cartografia: 9 parcelas, 55.74 ha: 14036A037000110000FO, 14036A037090060000FD, 14036A037000120001GL, 14036A038090050000FL, 14036A038000240000FX, 14036A038000250000FI, 14036A038090030000FQ, 14036A038000260000FJ, 14030A013000280000DE
| RC | municipio (prov) | pol/parc | ha | monte segun Catastro | cultivo dominante | construcciones | lat,lon | ocupacion suelo |
|---|---|---|---|---|---|---|---|---|
| 14036A037000110000FO | HORNACHUELOS (CÓRDOBA) | 37/11 | 0.017 | no_monte (0% monte) | NARANJO | 1 | 37.76809,-5.14178 | - |
| 14036A037090060000FD | HORNACHUELOS (CÓRDOBA) | 37/9006 | 0.417 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 37.77105,-5.14069 | - |
| 14036A037000120001GL | HORNACHUELOS (CÓRDOBA) | 37/12 | 0.029 | sin datos | - | 3 | 37.77073,-5.13816 | Ocupacion suelo IGN (CORINE/SIOSE) [LC.LandCoverSurfaces]: {"type":"FeatureCollection","features":[{"type":"Feature","id":"siose_ar2017.d0990a53-09ed-4e82-a554-455236f64569","geometry":{"type":"Polyg |
| 14036A038090050000FL | HORNACHUELOS (CÓRDOBA) | 38/9005 | 2.689 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 37.76085,-5.15435 | - |
| 14036A038000240000FX | HORNACHUELOS (CÓRDOBA) | 38/24 | 6.294 | no_monte (0% monte) | OLIVAR | 0 | 37.76582,-5.13954 | - |
| 14036A038000250000FI | HORNACHUELOS (CÓRDOBA) | 38/25 | 14.691 | no_monte (0% monte) | OLIVAR | 0 | 37.76598,-5.13554 | - |
| 14036A038090030000FQ | HORNACHUELOS (CÓRDOBA) | 38/9003 | 4.441 | no_monte (0% monte) | VÍA DE COMUNICACIÓN DE DOMINIO PÚBLICO | 0 | 37.75852,-5.14923 | - |
| 14036A038000260000FJ | HORNACHUELOS (CÓRDOBA) | 38/26 | 22.128 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 37.76074,-5.13435 | - |
| 14030A013000280000DE | FUENTE PALMERA (CÓRDOBA) | 13/28 | 5.035 | no_monte (0% monte) | LABOR O LABRADÍO REGADÍO | 0 | 37.75937,-5.13253 | - |
