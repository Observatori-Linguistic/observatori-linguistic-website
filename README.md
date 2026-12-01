# Dades · Observatori Lingüístic Escolar

`centres.json` conté la fitxa de cada centre educatiu de Catalunya amb segon cicle
d'infantil, primària, ESO o batxillerat: 2.936 centres, dels quals 2.074 tenen el
projecte lingüístic analitzat. Són les mateixes dades que mostra el web, amb la cita
literal de cada dada i l'enllaç al document original. Llicència: CC BY 4.0.

*Versión en castellano más abajo.*

## D'on surten les dades

1. **Centres.** El cens és el Directori de centres docents del Departament d'Educació
   (dades obertes, curs 2026/27).
2. **Documents.** Per a cada centre es recull el projecte lingüístic que publica a la seva
   web. L'original es conserva al repositori
   [observatori-linguistic-documents](https://github.com/Observatori-Linguistic/observatori-linguistic-documents).
3. **Lectura.** Cada document es llegeix amb el mateix protocol: per a cada llengua i
   cada curs, el paper que li dona el document, amb la frase literal que ho justifica.
4. **Verificació.** Cada cita es comprova literalment contra el text del document.

## Regles

- Totes les llengües es descriuen amb les mateixes categories.
- Per a cada llengua i curs es desa el paper de més pes que li dona el document.
- «No s'ensenya» (el document descriu el curs i no li dona cap paper) i «el document
  no ho diu» (el document no en parla) es compten per separat.
- Només compten els cursos que el centre imparteix.

## Estructura

```
{ "meta":    { "dades_actualitzades": "2026-11-08", "cursos": [...], "n_centres": 2936, ... },
  "centres": [ { "codi": "08056614", "nom": "Escola Cirera", ... }, ... ] }
```

Cursos: `P3` `P4` `P5` · `1PRI`–`6PRI` · `1ESO`–`4ESO` · `1BAT` `2BAT`.
Llengües: `ca`, `es`, `en`, `altres` (altres llengües estrangeres) i `oc` (aranès, a la Val d'Aran).

### Tots els centres

| Camp | Contingut |
|---|---|
| `codi` | Codi del centre al Directori de centres docents |
| `nom`, `municipi`, `districte`, `comarca` | `districte`, només a Barcelona |
| `titularitat` | `public`, `concertat` o `privat` |
| `etapes_imparteix` | `infantil`, `primaria`, `eso`, `batxillerat` |
| `estat` | `analitzat` o `no_publica` (el centre no publica el projecte lingüístic) |
| `url` | Fitxa del centre al web, en català i castellà |
| `web_centre`, `web_revisada` | Centres `no_publica`: la web revisada |

### Centres analitzats

| Camp | Contingut |
|---|---|
| `document` | `tipus` (`projecte_linguistic` o `projecte_educatiu`), `url` original, `copia_arxivada`, `descarregat`, `sha256`, `any` i la frase d'on surt (`any_frase`) |
| `avisos` | `document_poc_detallat`, `document_nomes_infantil_primaria`, `comparteix_document_amb` |
| `rols` | Paper de cada llengua a cada curs (taula 1) |
| `cites_llengues` | Cada cita, amb la llengua i els cursos que justifica |
| `altres_llengues_estrangeres` | Noms de les altres llengües estrangeres (francès, alemany…) |
| `materies_en_altres_llengues` | Matèries no lingüístiques en una altra llengua: llengua, àrea, cursos i cita |
| `families` | Comunicació escrita amb les famílies per llengua (taula 2), nota i cita |
| `fora_aula` | Llengua fora de l'aula: `caracter` (`norma`, `recomanacio`, `descriptiu`, `lliure`, `no_consta`), `ambits`, `llengues`, descripció i cita |
| `alumnat` | Llengua de l'alumnat a casa: `majoritaria`, `mesura` (`llengua_familiar`, `llengua_materna`, `origen`), `any_dades`, `ambit_dades` (`centre` o `municipi`), `percentatges` i cita |
| `diferencies_tracte` | Normes que tracten diferent les persones segons la llengua: àmbit, llengües, descripció i cita |
| `justificacions` | Frases on el document explica per què dona un paper a una llengua |
| `nota` | Observació sobre el document, en català i castellà |

**Taula 1 · `rols`**

| Codi | Al web | Significat |
|---|---|---|
| `vehicular` | Llengua de les classes | S'hi fan les classes |
| `materia` | Alguna matèria | A més de la seva assignatura, alguna matèria no lingüística |
| `assignatura` | Assignatura | Assignatura de llengua amb horari propi, per a tot el grup |
| `optativa` | Optativa | Assignatura que l'alumnat pot triar |
| `ocasional` | Ocasional | Sense horari propi: contes, cançons, rutines |
| `no_s_ensenya` | No s'ensenya | El document descriu el curs i no li dona cap paper |
| `no_consta` | El document no ho diu | El document no en parla |
| `null` | — | El centre no imparteix aquest curs |

**Taula 2 · `families`**

`escrit_sempre` (per escrit, sempre) · `escrit_en_part` (per escrit, en part) ·
`escrit_a_peticio` (per escrit, si la família ho demana) · `nomes_oral` (només de
paraula) · `traductors_mediadors` (amb traductors o mediadors) · `no_previst` (el
document no ho preveu) · `no_consta` (el document no parla de la comunicació amb les
famílies).

---

# Datos · Observatorio Lingüístico Escolar

`centres.json` contiene la ficha de cada centro educativo de Cataluña con segundo ciclo
de infantil, primaria, ESO o bachillerato: 2.936 centros, de los que 2.074 tienen el
proyecto lingüístico analizado. Son los mismos datos que muestra la web, con la cita
literal de cada dato y el enlace al documento original. Licencia: CC BY 4.0.

## De dónde salen los datos

1. **Centros.** El censo es el Directori de centres docents del Departament d'Educació
   (datos abiertos, curso 2026/27).
2. **Documentos.** De cada centro se recoge el proyecto lingüístico que publica en su
   web. El original se conserva en el repositorio
   [observatori-linguistic-documents](https://github.com/Observatori-Linguistic/observatori-linguistic-documents).
3. **Lectura.** Cada documento se lee con el mismo protocolo: para cada lengua y cada
   curso, el papel que le da el documento, con la frase literal que lo justifica.
4. **Verificación.** Cada cita se comprueba literalmente contra el texto del documento.

## Reglas

- Todas las lenguas se describen con las mismas categorías.
- Para cada lengua y curso se guarda el papel de más peso que le da el documento.
- «No se enseña» (el documento describe el curso y no le da ningún papel) y «el
  documento no lo dice» (el documento no habla de ella) se cuentan por separado.
- Solo cuentan los cursos que imparte el centro.

## Estructura

Los campos y los códigos son los de la versión en catalán. Equivalencias de los códigos:

| `rols` | En la web |
|---|---|
| `vehicular` | Lengua de las clases |
| `materia` | Alguna asignatura |
| `assignatura` | Asignatura |
| `optativa` | Optativa |
| `ocasional` | Ocasional |
| `no_s_ensenya` | No se enseña |
| `no_consta` | El documento no lo dice |
| `null` | El centro no imparte ese curso |

| `families` | En la web |
|---|---|
| `escrit_sempre` | Por escrito, siempre |
| `escrit_en_part` | Por escrito, en parte |
| `escrit_a_peticio` | Por escrito, si la familia lo pide |
| `nomes_oral` | Solo de palabra |
| `traductors_mediadors` | Con traductores o mediadores |
| `no_previst` | El documento no lo prevé |
| `no_consta` | El documento no habla de la comunicación con las familias |
