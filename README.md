# Pokémon Verde — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/game-boy/pokemon-verde)**.

Traducción al castellano de España de Pocket Monsters Midori para Game Boy, hecha directamente a partir de la revisión 1 japonesa. Conserva los gráficos de Verde y las referencias culturales del guion japonés. Los dos parches comparten el texto y cambian la nomenclatura. Puedes elegir, por ejemplo, entre Oak, Pueblo Paleta y Bulbasaur u Okido, Masara y Fushigidane.

## Descargas

**[Versión 1.1 en revisión](https://github.com/johanderohan/pokemon-verde-traduccion-es/releases/tag/v1.1)** · 27 de diciembre de 2026

| Parche | MD5 de la ROM resultante |
| --- | --- |
| [Nombres de España](https://github.com/johanderohan/pokemon-verde-traduccion-es/releases/download/v1.1/pokemon-verde-v1.1-nombres-es.xdelta) | `a83cd5128c0c4bdef00d40d37113e179` |
| [Nombres japoneses](https://github.com/johanderohan/pokemon-verde-traduccion-es/releases/download/v1.1/pokemon-verde-v1.1-nombres-jp.xdelta) | `72b64e83eb1d15e00b3be2ee969b4492` |

## Instalación

1. Comprueba que tienes una copia propia de Pocket Monsters - Midori (Japan) (Rev 1) (SGB Enhanced).gb, de 524 288 bytes y MD5 16ddd8897092936fbc0e286c6a6b23a2.
2. Descarga un solo archivo XDELTA. El sufijo nombres-es indica nombres habituales en España y nombres-jp indica nombres japoneses romanizados. Ambos están en castellano.
3. Aplica el parche sobre la ROM limpia con Delta Patcher o xdelta3 y guarda el resultado con otro nombre. Para probar ambos parches, usa dos copias independientes del original.
4. Verifica que el resultado ocupa 1 048 576 bytes y que su MD5 coincide con la variante elegida. Si vienes de otra versión, conserva una copia de tu partida. Empieza una partida nueva y usa archivos de guardado separados.

Ejemplo para los nombres habituales en España, con la copia original llamada `midori.gb`.

```sh
xdelta3 -d -s midori.gb pokemon-verde-v1.1-nombres-es.xdelta verde-es.gb
```

## Comprobaciones y límites

- Se ha jugado desde el inicio hasta el laboratorio y el primer combate con el rival en ambas variantes. Se ha comprobado el guardado y la carga en una nueva instancia de PyBoy.
- Las pruebas del Centro Pokémon, la compra y la venta en Ciudad Verde usaron una partida con cambios dirigidos de posición, PS y banderas. El Hall de la Fama y los créditos se probaron mediante un salto dirigido.
- En PyBoy se han contrastado los nombres, las categorías y las páginas de las 151 fichas de cada variante. Una prueba dirigida del intérprete ejecutó 2402 grupos de texto por variante con datos de ensayo. No reproduce todas las combinaciones posibles de acciones y ventanas.
- Traducción y revisión asistidas por IA, sin partida completa ni revisión humana independiente.
- Los nombres del jugador, del rival y los motes admiten cinco caracteres. El equipo y otras listas estrechas usan nombres abreviados. Los movimientos se abrevian a siete celdas cuando hace falta.
- No se ha probado el cable de enlace entre dos consolas, el juego en hardware real ni todas las rutas opcionales. Pueden quedar erratas o ajustes de texto pendientes.
- La ROM traducida usa MBC3 con batería. No se garantiza la compatibilidad con partidas previas, otras versiones o intercambios. Se conservan el logotipo japonés y pequeños rótulos del escenario original.

## Cambios de la versión 1.1

- El menú de equipo muestra «Pokémon» completo, incluso con el submenú abierto.
- Se ajustan los avisos de Éter, Más PP y aprendizaje de movimientos para que el selector no tape las preguntas.
- Tras vencer a un entrenador, pulsa A para pasar de su nombre a su diálogo. Se han corregido también los mensajes de experiencia, desobediencia y golpes múltiples.
- Los precios de los premios del casino siguen visibles al confirmar. Se han ajustado el diploma, los rótulos del PC y los mensajes de evolución e intercambio.

## Cambios de la versión 1.0

- Primera versión en castellano con dos opciones de nombres para la edición japonesa de Game Boy.
- Incluye diálogos, menús, las 151 fichas de la Pokédex, 165 movimientos, objetos, mapas y créditos.
- Tipografía de trazo uniforme con tildes y eñes. Los nombres de las especies pueden ocupar hasta once letras en la ficha y en el marcador de combate.

## Huellas SHA-256

- ROM japonesa Rev 1 original · `3f0dc460ca8d06be1c9ac96307c939c0ea7baa366b40c2f1f4ad63242b6c4816`
- ROM traducida · Nombres de España · `f44a2b81eaae69cc9d3b5e9bb6f3c09d60b732937aa4ec546f9ebaab1efe2574`
- Parche XDELTA · Nombres de España · `82c4b68b009d7eee20b3cfcdf1b26f624f2fe623079ce7f069b3366927459db6`
- ROM traducida · Nombres japoneses · `c10a6739eb5c8d477bbe3661acaa87dba426f36a20997690cec2de6ada1b4047`
- Parche XDELTA · Nombres japoneses · `e8cdfe6c58bb9dd6298228929e82667d17d013c19eb6b97c8209e457787e76bb`

## Aviso

Proyecto de aficionados sin vinculación oficial con Nintendo, Game Freak o Creatures. Los derechos del juego y las marcas pertenecen a sus titulares. Solo se distribuyen los parches. Necesitas tu propia copia del juego.
