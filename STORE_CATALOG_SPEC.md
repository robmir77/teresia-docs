# Teresia — Store Catalog Specification

- Version: 0.1
- Scope: TER-03 / TER-04, Fase 1
- Geographic pilot: Milano e hinterland
- Status: schema/API foundation implemented; catalog population and provider selection pending

## 1. Purpose

The catalog contains stable reference data about retail brands, legal/local operators, and physical stores. It is not a promotional offer database. Store data may be persisted because it is required to locate retailers and calculate distances; offers and promotional prices remain live, transient responses under ADR-008.

## 2. Identity model

- **Retailer**: customer-facing brand/signage (for example, the brand shown on the storefront).
- **Retail operator**: legal company, cooperative, franchisee or local operator that manages a store. It may vary between stores carrying the same retailer brand.
- **Store**: one physical location with its own address, coordinates, status and source reference.
- **Catalog source**: the authorized source or documented manual verification used to establish the store record.

Never infer the legal operator from the brand name. For example, a store carrying a cooperative brand must retain the operator identified for that specific location.

## 3. Required store attributes

| Attribute | Rule |
|---|---|
| Stable Teresia ID | UUID, independent from external IDs |
| Retailer | Required reference to a Retailer |
| Operator | Optional reference to RetailOperator; keep source label when unresolved |
| External reference | Required source-scoped reference; unique together with source ID |
| Store name | Required |
| Address | Street and civic number when available |
| Municipality | Required |
| Postal code / province / region | Persist when verified |
| Country | ISO 3166-1 alpha-2; default IT for the pilot |
| Latitude / longitude | WGS84; required, range-checked |
| Location verification | Required timestamp and source provenance |
| Coordinate accuracy | Optional metres; do not imply route accuracy |
| Status | ACTIVE, TEMPORARILY_CLOSED, PERMANENTLY_CLOSED, PENDING_VERIFICATION |
| Image URL | Optional; allowed only with verified rights reference |
| Contact / website | Optional and source-backed |

## 4. Geographic search

The API accepts WGS84 origin coordinates and a radius from 0.5 to 50 km. PostGIS geography uses metres and geodesic distance. Nearby results:
- include only ACTIVE stores and ACTIVE retailers;
- include only stores tied to an enabled catalog source with APPROVED rights;
- are constrained by ST_DWithin to the requested radius;
- are ordered by ST_Distance from the origin;
- report distance in metres and label it straight_line.

The API does not claim road distance or travel time. Those require a separately qualified routing provider.

## 5. Source and image governance

A catalog source is eligible for public results only when rights_status is APPROVED and enabled is true. Public web pages do not automatically authorize extraction or redistribution. A manual verification source can be used only when a person has documented the origin and verification evidence.

An image URL must have image_rights_status VERIFIED and a non-empty image_rights_reference. Otherwise the API must omit the image and the mobile client displays its neutral fallback.

## 6. Population and change control

- No fabricated or illustrative store records in shared or production databases.
- No scraping, crawling or bulk import from retailer pages without documented permission.
- Initial catalog population must use a signed/approved data feed, a provider contract, an explicitly licensed dataset, or individually verified records entered through a controlled process.
- Keep source reference, source verification date and coordinate verification evidence.
- Do not overwrite a verified address/coordinate with lower-quality geocoding without review.
- Store closures and moves are status/address changes, not deletions that erase auditability.
- Do not store offer payloads, current promotional prices, flyers or historical price observations in these tables.

## 7. API

- `GET /api/v1/stores/nearby?lat=&lon=&radiusKm=&retailer=&limit=`
- `GET /api/v1/stores/{storeId}`

The nearby endpoint is read-only and public. No public catalog write endpoint is provided. Catalog administration/import must be protected by a separate administrative authorization model before it is exposed.

## 8. Open decisions

1. Managed PostgreSQL provider and region (Neon, Render PostgreSQL or other).
2. Address/geocoding provider and licensing/attribution requirements.
3. Routing provider if road distance or ETA is required.
4. Initial municipality list and measurable store coverage for the Milan pilot.
5. Authorized catalog sources and image/logo rights for each retailer/operator.

## 9. Acceptance criteria

- Database migration installs PostGIS, normalized retailer/operator/store/source tables and a GiST geographic index.
- Coordinates and source references are validated and traceable.
- Nearby query excludes inactive or unauthorized source records and stores outside the radius.
- Store detail returns only eligible active records.
- API and mobile distinguish straight-line distance from road distance.
- Images without verified rights are never returned.
- No offer or promotional price is persisted.


## 10. Candidate staging (DS49)

The DS49 administrative dataset is ingested first into the non-public `store_import_candidates` staging table, never directly into `stores`.

- Preserve the complete source row in `raw_record` (JSONB), source-scoped reference and snapshot date.
- Candidate types distinguish `SUPERMARKET_ATECO`, `MINIMARKET_ATECO` and the broader `FOOD_SECTOR`; an ATECO label is a lead, not proof of current operation or chain identity.
- All imported rows start at `PENDING_REVIEW`; quality flags record missing coordinates/CAP/ATECO/brand, mixed/special sectors and shared addresses/coordinates.
- Staging has no public API and is not queried by nearby or offer search. Only reviewed and reconciled candidates may be promoted to `stores`, with verified retailer/operator association and location evidence.
- DS49 attribution must be shown wherever derived catalog records are exposed. Its license does not grant rights to retailer logos, images, offers or prices.


### Promozione controllata a catalogo

Un candidato può essere promosso a `stores` solo dopo:
1. corrispondenza esatta dell'indirizzo con il localizzatore ufficiale dell'insegna;
2. evidenza che il punto vendita è attivo (scheda corrente, orari o volantini attivi);
3. associazione retailer verificata;
4. coordinate controllate con il link mappa del localizzatore o altra fonte autorizzata;
5. registrazione della fonte di verifica, data e note di revisione.

Se la fonte non dichiara un'accuratezza metrica, `coordinate_accuracy_meters` deve restare NULL; non assegnare un valore arbitrario. Conservare il riferimento alla pagina ufficiale nel campo `website` e la decisione nel record di staging. Nessuna immagine/logo viene abilitata senza diritti separati.
