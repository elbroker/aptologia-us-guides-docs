---
title: "Datos abiertos del arriendo en Colombia: CSV y API, actualizados cada noche"
description: "Precio mediano y cuartiles del arriendo por ciudad y barrio en Colombia, medidos cada noche sobre 26 portales e inmobiliarias. Descarga en CSV o consu"
---

# Datos abiertos del arriendo en Colombia: CSV y API, actualizados cada noche

*Precio mediano y cuartiles del arriendo por ciudad y barrio en Colombia, medidos cada noche sobre 26 portales e inmobiliarias. Descarga en CSV o consulta por API (JSON). Licencia CC BY 4.0.*

Según Aptología, precio mediano y cuartiles del arriendo por ciudad y barrio en Colombia, medidos cada noche sobre 26 portales e inmobiliarias. (https://www.aptologia.com/datos-abiertos)

## Datos abiertos del arriendo en Colombia

Todo lo que Aptologia mide cada noche sobre 26 portales e inmobiliarias —precio mediano, cuartiles, oferta y mediana por tamaño, por ciudad y por barrio— se puede descargar en CSV o consultar por API, sin registro, con licencia CC BY 4.0 y una condición: atribución con enlace (abajo, «Licencia»).

Índice Aptologia del arriendo, mes a mes →Widgets para tu sitio →

## La API (JSON)

Solo lectura, sin llave, con CORS abierto. Cacheada una hora. Descripción para máquinas: /api/abierta/openapi.json.

| Qué | Cómo |
| --- | --- |
| Ciudades con datos al 22 de noviembre de 2026 | /api/abierta/ciudades |
| El parte del día de una ciudad + serie 30 días | /api/abierta/hoy?ciudad=bogota |
| Todos los barrios de una ciudad, al 22 de noviembre de 2026 | /api/abierta/barrios?ciudad=bogota |
| Un barrio + serie 30 días | /api/abierta/barrio?ciudad=bogota&barrio=cedritos |

Parámetros opcionales: tipo (apartamento, apartaestudio, casa; vacío = apartamentos) y operacion (arriendo o venta).

curl "https://www.aptologia.com/api/abierta/barrio?ciudad=bogota&barrio=cedritos" &#123; "fuente": "Aptologia", "licencia": "CC BY 4.0", "atribucion": &#123; "requerida": true, "texto": "Datos: Aptologia", "url": "https://www.aptologia.com/arriendo/bogota/cedritos", "html": "<a href="https://www.aptologia.com/arriendo/bogota/cedritos">Datos: Aptologia</a>" &#125;, "al 22 de noviembre de 2026": &#123; "fecha": "…", "avisos": 901, "p25": 2218000, "mediana": 2800000, "p75": 3300000, "mediana_por_tamano": &#123; "1": …, "2": 3000000, "3+": …, "con_parqueadero": … &#125; &#125;, "serie_30_dias": [ … ] &#125;

## Descargas en CSV

Un archivo por ciudad con todos sus barrios (cuartiles, parqueadero, teléfono), con la fecha de la foto en el nombre:

MedellínBogotáCaliBarranquillaEnvigadoSabanetaRionegroBelloCartagenaPereiraItagüíBucaramangaManizalesChíaCartagena de IndiasArmeniaCúcutaEstrellaLa EstrellaSanta MartaFloridablancaCajicáSoachaJamundíMadrid

Y el parte diario, ciudad por ciudad: Medellín · Bogotá · Envigado · Barranquilla · Sabaneta · Cali · Rionegro · Cartagena · Bello · Pereira.

## Método, en corto

- Se toman los avisos vivos cada noche (los que siguen publicados), sin repetir el mismo aviso.
- Se descartan precios fuera del rango sano de cada operación (arriendo $200.000–$30.000.000).
- Solo zonas con 15 avisos o más; por debajo, una mediana no dice nada.
- Es precio pedido, no firmado, y no incluye administración salvo que el aviso la sume.
- El barrio es el que declara el aviso; los municipios vecinos que algún portal cuelga bajo la ciudad no se listan.
## Licencia: CC BY 4.0 con atribución y enlace

Los datos, los CSV, las respuestas de la API, el índice y las gráficas se publican bajo Creative Commons Atribución 4.0 Internacional. Puedes copiarlos, transformarlos y usarlos para cualquier fin, también comercial, con una condición:

- Atribución con enlace. Junto a la cifra, la tabla o la gráfica, escribe «Datos: Aptologia» con un enlace visible a la página de Aptologia de la que sale el dato: la de la ciudad (https://www.aptologia.com/arriendo/bogota), la del barrio (…/arriendo/bogota/cedritos) o la del índice del mes (…/indice/2026-10). En un medio impreso o un video, escribe la dirección.
- Sin cambiar la cifra. Si la recalculas o la combinas con otros datos, dilo («cálculos propios con datos de Aptologia»).
- Sin sugerir respaldo. Citar no implica que Aptologia avale tu publicación.
La URL exacta va en cada respuesta, para que la integración no tenga que adivinarla:

| Dónde | Qué trae |
| --- | --- |
| API (JSON) | el campo atribucion: texto, url y el html listo para pegar |
| Cabeceras HTTP (API y CSV) | Link: <…/licenses/by/4.0/>; rel="license", <url>; rel="cite-as", X-Licencia y X-Atribucion |
| CSV del índice | las columnas fuente y licencia en cada fila, que viajan con el dato |
| Widget, gráficas y sello | el código ya trae la línea de la fuente con su enlace (/widgets) |

Ejemplo para una nota: «El arriendo mediano en Cedritos es de $2.800.000 al mes (Datos: Aptologia).»

## Datasets publicados (Zenodo, Kaggle, Hugging Face…)

244 cortes con DOI para citar, cada uno con su hallazgo y sus copias en los portales de datos abiertos.

### Demanda frente a oferta (84)

- Demanda de arriendo que pide amoblado en Colombia: requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartaestudios en Bogotá: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartaestudios en Cali: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Demanda de apartaestudios en arriendo en Colombia: requerimientos, búsquedas y oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartaestudios en Medellín: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 1 habitación en arriendo en Bogotá: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 1 habitación en arriendo en Cali: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 2 habitaciones en arriendo en Barranquilla: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 2 habitaciónes en arriendo en Bogotá: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 2 habitaciónes en arriendo en Cali: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 2 habitaciones en arriendo en Medellín: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 3 habitaciones en arriendo en Barranquilla: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 3 habitaciónes en arriendo en Bogotá: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Apartamentos de 3 habitaciones en arriendo en Cali: tope de búsqueda y requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartamentos en Barranquilla: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartamentos en Bogotá: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartamentos en Bucaramanga: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartamentos en Cali: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartamentos en Medellín: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de apartamentos en Sabaneta: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de casas en Bogotá: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo de casas en Cali: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Demanda de casas en arriendo en Colombia: requerimientos, búsquedas y oferta publicada (Aptologia, noviembre 2026)
- Arriendo de casas en Medellín: lo que busca y puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Arriendo en Barranquilla por número de habitaciones: demanda (requerimientos y búsquedas) vs precio publicado (Aptologia, noviembre 2026)
- Arriendo en Bogotá por número de habitaciones: demanda (requerimientos y búsquedas) vs precio publicado (Aptologia, noviembre 2026)
- Arriendo en Cali por número de habitaciones: demanda (requerimientos y búsquedas) vs precio publicado (Aptologia, noviembre 2026)
- Habitaciones que busca la demanda de arriendo en Colombia vs precio publicado por número de habitaciones (Aptologia, noviembre 2026)
- Arriendo en Medellín por número de habitaciones: demanda (requerimientos y búsquedas) vs precio publicado (Aptologia, noviembre 2026)
- Demanda de arriendo que pide mascotas en Colombia: requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Arriendo con parqueadero en Bogotá: requerimientos que lo piden vs oferta publicada (Aptologia, noviembre 2026)
- Arriendo con parqueadero en Cali: requerimientos que lo piden vs oferta publicada (Aptologia, noviembre 2026)
- Demanda de arriendo que pide parqueadero en Colombia: requerimientos vs oferta publicada (Aptologia, noviembre 2026)
- Brecha entre demanda y oferta de arriendo por barrio en Colombia: tabla agregada (Aptologia, noviembre 2026)
- Requerimientos de vivienda recibidos por chat web en Colombia: ciudad, tipo, presupuesto y comparación entre canales (Aptologia, noviembre 2026)
- Requerimientos de vivienda recibidos por formulario web en Colombia: ciudad, tipo, presupuesto y comparación entre canales (Aptologia, noviembre 2026)
- Requerimientos de vivienda recibidos por requerimiento web en Colombia: ciudad, tipo, presupuesto y comparación entre canales (Aptologia, noviembre 2026)
- Requerimientos de vivienda recibidos por WhatsApp en Colombia: ciudad, tipo, presupuesto y comparación entre canales (Aptologia, noviembre 2026)
- Demanda de vivienda en Colombia, semana del 2026-10-12: búsquedas, topes de precio y requerimientos (Aptologia, corte semanal)
- Demanda de vivienda en Colombia, semana del 2026-10-19: búsquedas, topes de precio y requerimientos (Aptologia, corte semanal)
- Demanda de vivienda en Colombia, semana del 2026-10-26: búsquedas, topes de precio y requerimientos (Aptologia, corte semanal)
- Estudios para oferentes de arriendo amoblado en Colombia, lote 11: competencia, m², portales y precio vs demanda (Aptologia, noviembre 2026)
- Estudios para oferentes de vivienda en Barranquilla, lote 11: competencia, m², portales y precio vs demanda por barrio (Aptologia, noviembre 2026)
- Estudios para oferentes de vivienda en Bogotá, lote 11: competencia, m², portales y precio vs demanda por barrio (Aptologia, noviembre 2026)
- Estudios para oferentes de vivienda en Cali, lote 11: competencia, m², portales y precio vs demanda por barrio (Aptologia, noviembre 2026)
- Estudios para oferentes de vivienda en Envigado, lote 11: competencia, m², portales y precio vs demanda por barrio (Aptologia, noviembre 2026)
- Estudios de demanda para oferentes inmobiliarios en Colombia, lote 10: primas por atributo y arrendar-o-vender (Aptologia, noviembre 2026)
- Estudios de demanda para oferentes inmobiliarios en Colombia, lote 11: competencia, valor del m² y precio vs demanda (Aptologia, noviembre 2026)
- Estudios de demanda para oferentes inmobiliarios en Colombia, lote 9: portales, administración e inmobiliarias (Aptologia, noviembre 2026)
- Estudios para oferentes de inmuebles que aceptan mascotas en Colombia, lote 11: competencia, m², portales y precio vs demanda (Aptologia, noviembre 2026)
- Estudios para oferentes de vivienda en Medellín, lote 11: competencia, m², portales y precio vs demanda por barrio (Aptologia, noviembre 2026)
- Estudios para oferentes de inmuebles con parqueadero (arriendo y venta) en Colombia, lote 11: competencia, m², portales y precio vs demanda (Aptologia, noviembre 2026)
- Serie diaria de interés por vivienda en Colombia: visitas por origen, búsquedas con tope y requerimientos (Aptologia, sep–nov 2026)
- Tope de precio en búsquedas de arriendo en Barranquilla: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Bello: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Bogotá: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Bucaramanga: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Cali: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Colombia: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Cúcuta: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Envigado: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Floridablanca: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Itagüí: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Manizales: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Medellín: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Pereira: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Tope de precio en búsquedas de arriendo en Sabaneta: cuánto puede pagar la demanda frente a la oferta publicada (Aptologia, noviembre 2026)
- Visitas desde asistentes de IA (ChatGPT, Copilot, Perplexity) a un portal de vivienda en Colombia: evolución semanal, ciudades y barrios (Aptologia, sep–nov 2026)
- Tráfico de un portal inmobiliario colombiano por origen: asistentes de IA (ChatGPT) vs Google vs directo (Aptologia, sep–nov 2026)
- Interés por vivienda en arriendo por ciudad en Colombia: visitas a páginas de aptologia.com y requerimientos escritos (Aptologia, sep–nov 2026)
- Interés por tipo de vivienda y de página en Colombia: visitas a aptologia.com por familia de página, semana, origen y ciudad (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Barranquilla: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Bogotá: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Bucaramanga: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Cali: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Cartagena: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Chia: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Cúcuta: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Manizales: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Medellín: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Neiva: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Pereira: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Rionegro: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
- Interés por vivienda por barrio y zona en Soacha: visitas, requerimientos y oferta publicada (Aptologia, sep–nov 2026)
### Estudios para quien busca vivienda (160)

- Estudios para quien busca vivienda sobre cuánto pesa la administración en el canon en Colombia, lote 9: cuánto pesa la administración sobre el arriendo (<10%, 10–15%, 15–20%, 20%+) frente al mismo segmento (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre la administración (cuota de admin) en Colombia, lote 7: cuota de administración: cuánto se paga, admin por m², y cuántos avisos caben con la admin incluida en el presupuesto (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre cuántos m² alcanza el presupuesto en Colombia, lote 6: con un presupuesto dado, cuántos avisos caben y qué área mediana alcanzas (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre cuántas amenidades declara el aviso en Colombia, lote 9: arriendo según nº de amenidades (balcón/conjunto/amoblado/mascotas/parqueadero): 0, 1 o 2+ frente al segmento (Aptologia, noviembre 2026)
- Estudios que buscan vivienda amoblada en Colombia, lote 1: precios, sobrecosto y presupuesto de vivienda amoblada (Aptologia, noviembre 2026)
- Estudios que buscan vivienda amoblada en Colombia, lote 2: precios, sobrecosto y presupuesto de vivienda amoblada (Aptologia, noviembre 2026)
- Estudios que buscan vivienda amoblada en Colombia, lote 3: precios, sobrecosto y presupuesto de vivienda amoblada (Aptologia, noviembre 2026)
- Estudios que buscan vivienda amoblada en Colombia, lote 4: precios, sobrecosto y presupuesto de vivienda amoblada (Aptologia, noviembre 2026)
- Estudios que buscan vivienda amoblada en Colombia, lote 5: precios, sobrecosto y presupuesto de vivienda amoblada (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre vivienda amoblada frente al mercado en Colombia, lote 8: arriendo amoblado frente al mismo segmento completo: precio y % de la oferta (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda que dudan entre arrendar o comprar (medido por m²) en Colombia, lote 7: años de arriendo que equivalen a comprar, medido por m² (COP/m² venta ÷ COP/m² arriendo anual) (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre la antigüedad del aviso en Colombia, lote 9: precio según si el aviso tiene ≤7, 8–14 o 15+ días frente al mismo segmento (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre el precio según el área en Colombia, lote 7: precio con menos de 50, 50–80, 80–120 o más de 120 m² frente al mismo segmento sin filtrar por área (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Armenia en Colombia, lote 7: arriendo y compra en Armenia: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Armenia en Colombia, lote 8: arriendo y compra en Armenia: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Armenia en Colombia, lote 9: arriendo y compra en Armenia: peso de la administración, antigüedad del aviso, habitaciones×baños, amenidades, barrio vs mediana ciudad y total canon+admin (Aptologia, noviembre 2026)
- Estudios que dudan entre arrendar o comprar en Colombia, lote 1: arrendar o comprar: años de arriendo que equivalen al precio de compra por barrio y segmento (Aptologia, noviembre 2026)
- Estudios que dudan entre arrendar o comprar en Colombia, lote 5: arrendar o comprar: años de arriendo que equivalen al precio de compra por barrio y segmento (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Colombia, lote 1: cuánto cuesta arrendar, presupuesto, barrios más baratos y costo total por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Colombia, lote 2: cuánto cuesta arrendar, presupuesto, barrios más baratos y costo total por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Colombia, lote 3: cuánto cuesta arrendar, presupuesto, barrios más baratos y costo total por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Colombia, lote 4: cuánto cuesta arrendar, presupuesto, barrios más baratos y costo total por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Colombia, lote 5: cuánto cuesta arrendar, presupuesto, barrios más baratos y costo total por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre la oferta de la última semana en Colombia, lote 7: avisos publicados en los últimos 7 días frente al resto del stock: % de oferta semanal y precio (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre la oferta nueva (últimos 14 días) en Colombia, lote 6: avisos publicados en los últimos 14 días frente al resto del stock: % de oferta nueva y precio (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre vivienda con balcón o terraza en Colombia, lote 8: arriendo con balcón o terraza frente al mismo segmento completo: precio y % de la oferta (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre el precio según número de baños en Colombia, lote 6: precio con 1, 2 o 3+ baños frente al mismo segmento (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 1: arriendo en Barranquilla por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 2: arriendo en Barranquilla por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 3: arriendo en Barranquilla por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 4: arriendo en Barranquilla por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 5: arriendo en Barranquilla por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Barranquilla en Colombia, lote 6: arriendo en Barranquilla: precio por m², piso, baños, estrato, oferta nueva, m² por presupuesto y barrio vs ciudad (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 7: arriendo en Barranquilla: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 8: arriendo en Barranquilla: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Barranquilla en Colombia, lote 9: arriendo en Barranquilla: peso de la administración, antigüedad del aviso, habitaciones×baños, amenidades, barrio vs mediana ciudad y total canon+admin (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Bello en Colombia, lote 7: arriendo y compra en Bello: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Bello en Colombia, lote 8: arriendo y compra en Bello: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Bello en Colombia, lote 9: arriendo y compra en Bello: peso de la administración, antigüedad del aviso, habitaciones×baños, amenidades, barrio vs mediana ciudad y total canon+admin (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 1: arriendo en Bogotá por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 2: arriendo en Bogotá por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 3: arriendo en Bogotá por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 4: arriendo en Bogotá por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 5: arriendo en Bogotá por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Bogotá en Colombia, lote 6: arriendo en Bogotá: precio por m², piso, baños, estrato, oferta nueva, m² por presupuesto y barrio vs ciudad (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 7: arriendo en Bogotá: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 8: arriendo en Bogotá: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Bogotá en Colombia, lote 9: arriendo en Bogotá: peso de la administración, antigüedad del aviso, habitaciones×baños, amenidades, barrio vs mediana ciudad y total canon+admin (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Bucaramanga en Colombia, lote 6: arriendo y compra en Bucaramanga: precio por m², piso, baños, estrato, oferta nueva, m² por presupuesto y barrio vs ciudad (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Bucaramanga en Colombia, lote 8: arriendo y compra en Bucaramanga: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Bucaramanga en Colombia, lote 9: arriendo y compra en Bucaramanga: peso de la administración, antigüedad del aviso, habitaciones×baños, amenidades, barrio vs mediana ciudad y total canon+admin (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Cajicá en Colombia, lote 7: arriendo y compra en Cajicá: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Cajicá en Colombia, lote 8: arriendo y compra en Cajicá: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 1: arriendo en Cali por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 2: arriendo en Cali por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 3: arriendo en Cali por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 4: arriendo en Cali por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 5: arriendo en Cali por barrio: cuánto cuesta, presupuesto, alternativas más baratas y dónde alcanza (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo en Cali en Colombia, lote 6: arriendo en Cali: precio por m², piso, baños, estrato, oferta nueva, m² por presupuesto y barrio vs ciudad (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 7: arriendo en Cali: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 8: arriendo en Cali: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios que buscan arriendo en Cali en Colombia, lote 9: arriendo en Cali: peso de la administración, antigüedad del aviso, habitaciones×baños, amenidades, barrio vs mediana ciudad y total canon+admin (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre el total a pagar (canon+administración) en Colombia, lote 9: total a pagar (canon+admin): mediana y cuánto suma la admin sobre el arriendo (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en El Carmen De Viboral en Colombia, lote 8: arriendo y compra en El Carmen De Viboral: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Cartagena en Colombia, lote 6: arriendo y compra en Cartagena: precio por m², piso, baños, estrato, oferta nueva, m² por presupuesto y barrio vs ciudad (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Cartagena en Colombia, lote 8: arriendo y compra en Cartagena: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Chía en Colombia, lote 6: arriendo y compra en Chía: precio por m², piso, baños, estrato, oferta nueva, m² por presupuesto y barrio vs ciudad (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Chía en Colombia, lote 8: arriendo y compra en Chía: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca comprar vivienda en Colombia, lote 1: cuánto cuesta comprar, presupuesto, barrios más baratos y administración por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca comprar vivienda en Colombia, lote 2: cuánto cuesta comprar, presupuesto, barrios más baratos y administración por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca comprar vivienda en Colombia, lote 3: cuánto cuesta comprar, presupuesto, barrios más baratos y administración por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca comprar vivienda en Colombia, lote 4: cuánto cuesta comprar, presupuesto, barrios más baratos y administración por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca comprar vivienda en Colombia, lote 5: cuánto cuesta comprar, presupuesto, barrios más baratos y administración por barrio, tipo y habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre vivienda en conjunto cerrado en Colombia, lote 8: arriendo en conjunto cerrado frente al mismo segmento completo: precio y % de la oferta (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Cúcuta en Colombia, lote 7: arriendo y compra en Cúcuta: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Cúcuta en Colombia, lote 8: arriendo y compra en Cúcuta: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre qué tanto varían los precios en Colombia, lote 8: dispersión de precios por barrio y segmento: p10, p90, razón p90/p10 y rango intercuartil (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Dosquebradas en Colombia, lote 7: arriendo y compra en Dosquebradas: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Dosquebradas en Colombia, lote 8: arriendo y compra en Dosquebradas: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Dosquebradas en Colombia, lote 9: arriendo y compra en Dosquebradas: peso de la administración, antigüedad del aviso, habitaciones×baños, amenidades, barrio vs mediana ciudad y total canon+admin (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre dueño directo vs inmobiliaria en Colombia, lote 8: arriendo de dueño directo frente a inmobiliaria en el mismo barrio y segmento: brecha de mediana (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en El Retiro en Colombia, lote 7: arriendo y compra en El Retiro: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en El Retiro en Colombia, lote 8: arriendo y compra en El Retiro: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Envigado en Colombia, lote 6: arriendo y compra en Envigado: precio por m², piso, baños, estrato, oferta nueva, m² por presupuesto y barrio vs ciudad (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Envigado en Colombia, lote 8: arriendo y compra en Envigado: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre el precio por estrato dentro de cada barrio en Colombia, lote 7: precio por estrato dentro de cada barrio frente al mismo segmento del barrio (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre el precio por estrato en Colombia, lote 6: precio por estrato 2–6, escalera de estratos de la ciudad y presupuestos que alcanzan (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Floridablanca en Colombia, lote 7: arriendo y compra en Floridablanca: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Floridablanca en Colombia, lote 8: arriendo y compra en Floridablanca: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Girardot en Colombia, lote 8: arriendo y compra en Girardot: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre el cruce habitaciones × baños en Colombia, lote 9: precio por cruce de habitaciones y baños (1h1b, 2h2b, 3h2b…) frente al mismo segmento (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre el precio según habitaciones en Colombia, lote 7: precio con 1, 2 o 3+ habitaciones frente al mismo segmento sin filtrar por habitaciones (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Ibagué en Colombia, lote 7: arriendo y compra en Ibagué: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Ibagué en Colombia, lote 8: arriendo y compra en Ibagué: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Itagüí en Colombia, lote 7: arriendo y compra en Itagüí: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Itagüí en Colombia, lote 8: arriendo y compra en Itagüí: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Jamundí en Colombia, lote 7: arriendo y compra en Jamundí: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Jamundí en Colombia, lote 8: arriendo y compra en Jamundí: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en La Calera en Colombia, lote 7: arriendo y compra en La Calera: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en La Calera en Colombia, lote 8: arriendo y compra en La Calera: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en La Ceja en Colombia, lote 7: arriendo y compra en La Ceja: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en La Ceja en Colombia, lote 8: arriendo y compra en La Ceja: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en La Estrella en Colombia, lote 7: arriendo y compra en La Estrella: área, habitaciones, estrato por barrio, administración, oferta de la semana, quién publica y lo más barato (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en La Estrella en Colombia, lote 8: arriendo y compra en La Estrella: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
- Estudios para quien busca vivienda sobre lo más barato que hay en Colombia, lote 7: lo más barato por barrio y segmento: p10, mediana de los 5 más baratos y descuento frente a la mediana (Aptologia, noviembre 2026)
- Estudios para quien busca arriendo o compra en Madrid en Colombia, lote 8: arriendo y compra en Madrid: balcón, conjunto, servicios, parqueaderos, tipo de inmueble, dueño directo vs inmobiliaria, barrio vs ciudad (p10/p90) y dispersión de precios (Aptologia, noviembre 2026)
