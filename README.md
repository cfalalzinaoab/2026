# Curso 26-27 · la web

La puerta del curso con sus materias, los calendarios de sesiones de Lengua
castellana (CAS) y de PAU +25 con sus páginas de ejercicios enlazadas sesión
por sesión, y los dossieres en PDF, enteros y partidos en cuadernos para
imprimir solo lo que se está dando.

**https://cfalalzinaoab.github.io/2026/**

## Qué hay

| ruta | qué es |
|---|---|
| `index.html` | la puerta: las materias y sus unidades |
| `cas-trimestres.html` | el calendario de CAS, sesión por sesión |
| `cas/dia-NN.html` | los ejercicios de cada día de CAS, que se corrigen en la propia página |
| `pau-trimestres.html` | el calendario de PAU +25, con sus cuarenta y siete sesiones y las tres semanas de vacaciones de Navidad |
| `pau/dia-NN.html` | los ejercicios de cada día de PAU +25 |
| `pau/invierno-*.html` | las seis páginas del dossier de invierno de PAU +25, enlazadas desde su semana de vacaciones |
| `pau-materiales.css` | lo único que PAU no comparte con CAS: la marca en rombo y la tinta carmín |
| `pdf/` | los dossieres de alumnado de CAS y de PAU +25, sus cuadernos sueltos con las soluciones aparte (los de PAU, en `pdf/pau/`: dieciocho del primer dossier y trece del segundo) y dos fichas de PAU +25 |
| `pdf/repaso/` | lo que la puerta de cada materia enlaza fuera del dossier: los repasos de las unidades 1 y 2 de Castellano 2 (cuaderno y soluciones en un PDF), la ficha de CD y CI de CAS y PAU +25, la práctica para el examen de CAS, los repasos de CAS del 26 de noviembre y del 3 de diciembre (actividades y soluciones en un PDF cada uno, en los dos letreros de neón que salen lo primero de la materia), el examen de práctica de Castellano 2 (examen sin comprensión oral y soluciones en un PDF, también en neón) y los dos repasos del primer trimestre de PAU +25 (el resumen visual y los ejercicios con soluciones, en un solo neón con un botón cada uno) y los ejercicios extra de perífrasis de CAS del 10 de diciembre, con soluciones, en un neón con el mapa de las perífrasis de `img/perifrasis-aspectuales-salto-con-pertiga.webp`. No lo copia ningún `publicar-web.py`: se cuelga a mano y se enlaza desde `NEON`, `REPASOS`, `FICHAS` y `EXAMEN` en `index.html` |
| `img/`, `audio/` | láminas, texturas, el sello del centro (lo escribe `_sello-cfa.py`, en la carpeta de arriba) y las pistas de la unidad 1 |
| `video/` | los vídeos de clase de CAS y PAU +25, con su fotograma de noche y el de plena luz; cómo se cuelga uno, en `video/LEEME.md` |
| `unidad-01.html` | la unidad 1 de Castellà 2 |

Es HTML estático. No hay servidor ni compilación: se abre `index.html` y
funciona.

## Qué no hay, y por qué

- **El ejemplar del profesorado.** Un sitio estático no puede reservar un
  archivo: la clave del portal es JavaScript y decide qué se pinta, no qué se
  sirve, así que cualquiera que tenga la URL descarga el PDF. El día que haga
  falta colgarlo, se cifra el propio PDF antes de subirlo.
- **Las herramientas de medida** (`_caja.js`, `_lam.js`, `_prueba-*`). Ninguna
  página las carga; se pegan a mano en la consola del navegador al medir.
- **Las copias de trabajo** (`index.antes-de*.html`, `*.bak-*`). Siguen en el
  disco de origen.

## Cómo se actualiza

Las páginas de CAS y de PAU +25 y los PDF no se editan aquí. Salen de sus dos
proyectos de material —`ACCESOS/Acceso Grado Superior` y `ACCESOS/Acceso
Selectividad25`— y los copia el `_analisis-libro/publicar-web.py` de cada uno.
Cada script escribe además su manifiesto (`cas-ejercicios-datos.js`,
`pau-ejercicios-datos.js`): de ahí saca su calendario qué sesión tiene página y
qué hay colgado para imprimir. El vínculo entre una sesión y su página es la
fecha, así que no hay ninguna lista que mantener a mano.

El de PAU +25 escribe también `pau-trimestres-datos.js`, con las cuarenta y
siete sesiones leídas de `TEMPORALIZACION-PAU25-26-27.md` y las tres semanas
de vacaciones de Navidad, que no son sesiones. Al mover una sesión
en la temporalización cambian solos el calendario, el rango de fechas de cada
cajón y el recuento de sesiones.

Después de pasar el script:

```bash
git add -A && git commit -m "publica los ejercicios del día N" && git push
```
