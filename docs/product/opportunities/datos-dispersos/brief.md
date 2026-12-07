---
created: 2026-12-04 19:52
status: framed
segment: Soloemprendedores de servicios profesionales que operan en Chile, con empresa
  constituida y facturación en el SII
personas: marcela-fuenzalida, ignacio-berrios, hector-pizarro, catalina-vergara
---

# Opportunity: Los datos dispersos producen un número en el que no confían

Los soloemprendedores de servicios profesionales en Chile mantienen la información de su
negocio repartida en herramientas que no se hablan; eso los obliga a un trabajo manual de
reconciliación cada mes, produce un número del que desconfían, y hace que los problemas
—un cliente que no pagó, un impuesto mal estimado— se descubran semanas o meses después.
Importa ahora porque es el problema sobre el que descansa la creencia 1 del producto: si
este costo no es real, no hay razón para dejar el stack gratuito.

## Segment and personas

- Marcela Fuenzalida (`primary`) — sufre el problema
- Ignacio Berríos (`secondary`) — sufre el problema, en forma más suave y autoinfligida
- Catalina Vergara (`negative`) — sufre el problema con fuerza, y está fuera del alcance
- Héctor Pizarro (`tertiary`) — no sufre este problema; sufre uno análogo entre sus 40
  clientes. Entra porque responde la creencia de viabilidad: puede vetar o recomendar
- Missing: ninguna

## Signals

| Señal                                                                                         | Provenance   | Fuente                                      |
| --------------------------------------------------------------------------------------------- | ------------ | ------------------------------------------- |
| Mantiene Excel, una app gratuita y su memoria, y los tres no coinciden                        | `synthetic`  | `personas/marcela-fuenzalida.md`            |
| Cierra el mes en 3–4 horas y aun así no confía en el número                                   | `synthetic`  | `personas/marcela-fuenzalida.md`            |
| Se entera de que un cliente no le pagó al revisar el banco por casualidad                     | `synthetic`  | `personas/marcela-fuenzalida.md`            |
| Su contador descubre los problemas dos meses después                                          | `synthetic`  | `personas/marcela-fuenzalida.md`            |
| Tiene tres planillas propias y ninguna está al día                                            | `synthetic`  | `personas/ignacio-berrios.md`               |
| En dos de las cinco plataformas a las que entra, el contador no puede bajar el libro completo | `synthetic`  | `personas/hector-pizarro.md`                |
| El target opera con Excel más herramientas gratuitas limitadas                                | `unverified` | PM — observación informal, sin registro     |
| Chipax y Maxa tienen versión gratuita, y son limitadas                                        | `unverified` | PM — no hay archivo en `evidence/research/` |
| Se inscribe en el sistema gratuito del SII y lo usa solo para emitir facturas; los libros y el F29 los hace el contador | `unverified` | PM — observación propia y de su círculo de ~10 soloemprendedores |

Ninguna señal `real`. La evidencia de Catalina queda fuera de la tabla: sufre el problema,
pero está fuera del segmento, así que no sostiene que el problema exista para estos
usuarios — sostiene que es más ancho que el alcance.

## Business outcome

Conversión a pago: que un soloemprendedor deje el stack gratuito y tome una suscripción.
Es el único resultado medible en un producto sin usuarios.

## Constraints

- Dependencia del SII: cualquier solución futura necesita las credenciales o el
  certificado digital del usuario para traer sus documentos tributarios. A verificar.
- Techo de precio: bajo $15.000 CLP al mes.
- Alcance cerrado: sin inventario; boletas de honorarios fuera por ahora.
- Ritmo: semanas, marcado por el curso.

## Beliefs

Registradas en `docs/product/overview.md`.

- [opportunity: datos-dispersos] [value] El soloemprendedor de servicios profesionales
  dedica dos o más horas en cada cierre de mes a reconciliar información entre
  herramientas que no se hablan, y desconfía lo suficiente del resultado como para no
  usarlo al tomar decisiones.
- [opportunity: datos-dispersos] [viability] Resolver la dispersión —y no perseguir pagos,
  ni seguir oportunidades, ni anticipar la caja— es lo que dispara la decisión de pagar.

Creencias del producto que tocan esta oportunidad: [product] 1 (pagarían por consolidar),
[product] 4 (un todo-en-uno básico le gana a tres gratuitas especializadas) y [product] 7
(no existe una solución integrada en Chile).

## Research agenda

| Creencia | Instrumento | Decisión que destraba | Para cuándo |
|---|---|---|---|
| [product] 7 | `/research-market` | Si tu diferencia es la integración o solo el CRM encima | Semana 1 — lo más barato |
| [opportunity] [value] | Entrevistas cortas a los conocidos ya identificados: de `unverified` a `real` sin reclutar | Si el problema existe con el costo que creemos, o hay que reencuadrar | Semana 1–2 |
| [opportunity] [viability] | Entrevista con ejercicio de ranking entre los cuatro problemas candidatos | Por cuál de los cuatro problemas parte el producto | Semana 2–3 |
| [product] 1 | Conversación de compra dentro de esas entrevistas: precio, no "¿pagarías?" | Si hay negocio o solo interés | Semana 3 |
| [product] 6 | Entrevista a Héctor y a uno o dos contadores más: bajo qué condición recomiendan o vetan | Si el contador es canal de distribución o barrera | Semana 3 |

## Candidate ideas (not evaluated)

- Un solo lugar que traiga las facturas de compra y venta del SII y muestre el flujo
- Vista de solo lectura para el contador, con descarga de libros
- Consolidación automática en reemplazo de la reconciliación manual

Son el insumo de `/explore-solutions`, no una lista corta. Ninguna compitió con nada
todavía.
