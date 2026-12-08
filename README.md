# Proiect C — Aprovizionare și stocuri (Faza 2, UiPath Studio)

Robot clasic, determinist, fără automatizare de interfață, implementat în **UiPath Studio (Cross-platform, VB)** pentru **Grupa 2 — Faza 2**, conform specificațiilor din *01 Ghid student*, *05 UiPath - fazele 2 și 3*, *Proiect C - Aprovizionare și stocuri* și contractului OpenAPI `C-procurement.json`.

## Versiune Studio și pachete

- **UiPath Studio**: `26.10.0.0` (compatibil cu Studio `2026.0+`)
- **Tip proiect**: Process, Cross-platform (`targetFramework: "Portable"`, `dotNetVersion: "net10.0"`, `expressionLanguage: "VisualBasic"`)
- **Pachete NuGet (`project.json`)**:
  - `UiPath.System.Activities` `[26.10.0]`
  - `UiPath.WebAPI.Activities` `[2.5.2]`
  - *(Fără `UiPath.UIAutomation.Activities` și fără pachete suplimentare.)*

## Cum se rulează

### 1. Din linia de comandă cu `@uipath/cli` (recomandat — același mod ca la notare)

Cerințe: Node.js 22+, `@uipath/cli` (`npm install -g @uipath/cli`), autentificare `uip login` în organizația Community, și variabilele `BPA_HUB` / `BPA_KEY` setate în mediul shell (niciodată în git):

```bash
export BPA_HUB=https://apb.majordom.tech
export BPA_KEY=<cheia-personala>

# Suita publică
python3 Instrumente/bpa_runner.py --project C --suite public -- \
  uip rpa run --file-path Main.xaml --project-dir "$(pwd)" --input-arguments "in_BaseUrl={base_url}"

# Suita sandbox (cu seed diferit)
python3 Instrumente/bpa_runner.py --project C --suite sandbox --seed 42 -- \
  uip rpa run --file-path Main.xaml --project-dir "$(pwd)" --input-arguments "in_BaseUrl={base_url}"

# Test de repornire (kill after 5 writes + 2 reporniri)
python3 Instrumente/bpa_runner.py --project C --suite public \
  --kill-after-writes 5 --invocations 2 \
  --stop-command "uip rpa execution cancel --project-dir '$(pwd)'" -- \
  uip rpa run --file-path Main.xaml --project-dir "$(pwd)" --input-arguments "in_BaseUrl={base_url}"

# Test CR-2 (cererea de modificare: limită de valoare pe comandă)
python3 Instrumente/bpa_runner.py --project C --suite change-request --change-request CR-2 -- \
  uip rpa run --file-path Main.xaml --project-dir "$(pwd)" --input-arguments "in_BaseUrl={base_url}"
```

### 2. Din UiPath Studio Desktop (`--manual`)

1. Porniți runner-ul:
   ```bash
   python3 Instrumente/bpa_runner.py --project C --suite public --manual
   ```
2. Copiați `BASE_URL` afișat în argumentul `in_BaseUrl` al `Main.xaml` (Default Value temporar), rulați `Main.xaml`, apoi apăsați `Enter` în terminal.
3. **Important**: ștergeți valoarea implicită a lui `in_BaseUrl` înainte de commit.

## Workflow-ul fiecărei reguli

| Regulă | Descriere | Workflow |
|---|---|---|
| **C-R01** | Articol retras (`discontinued = true` → `NO_ACTION` / `ITEM_DISCONTINUED`) | [`Rules/C_R01_Discontinued.xaml`](Rules/C_R01_Discontinued.xaml) |
| **C-R02** | Poziția de stoc (`on_hand - reserved + incoming`, `OPEN`, `eta <= data + horizon_days`) | [`Rules/C_R02_StockPosition.xaml`](Rules/C_R02_StockPosition.xaml) |
| **C-R03** | Punct de reaprovizionare (`ceil(avg_daily_demand * reference_lead_time_days) + safety_stock`) | [`Rules/C_R03_ReorderPoint.xaml`](Rules/C_R03_ReorderPoint.xaml) |
| **C-R04** | Necesar și cantitate de comandă per ofertă (`need`, `base`, `max(base, ceil(moq/pack)*pack)`) | [`Rules/C_R04_OrderQuantity.xaml`](Rules/C_R04_OrderQuantity.xaml) |
| **C-R05** | Eligibilitate oferte (furnizor `ACTIVE`, valabilitate, `lead_time_days`, `max_qty`) | [`Rules/C_R05_OfferEligibility.xaml`](Rules/C_R05_OfferEligibility.xaml) |
| **C-R06** | Cost oferte (treaptă `min_qty <= quantity`, curs RON/EUR, `round2` half-up) | [`Rules/C_R06_OfferCosting.xaml`](Rules/C_R06_OfferCosting.xaml) |
| **C-R07** | Selecția ofertei optime (`total_cost_ron`, `lead_time_days`, `on_time_rate`, `supplier_id`) | [`Rules/C_R07_SupplierSelection.xaml`](Rules/C_R07_SupplierSelection.xaml) |
| **C-R08** | Verificare scumpire exactă fără rotunjire (`PRICE_INCREASE_REVIEW`) | [`Rules/C_R08_PriceIncrease.xaml`](Rules/C_R08_PriceIncrease.xaml) |
| **C-R09** | Verificare buget centru de cost (`spent + total_cost_ron > budget_ron`, `BUDGET_EXCEEDED`) | [`Rules/C_R09_BudgetCheck.xaml`](Rules/C_R09_BudgetCheck.xaml) |
| **C-R10** | Crearea comenzilor de achiziție per furnizor (linii sortate după `sku`, cheie `{supplier_id}:po`) | [`Rules/C_R10_CreatePurchaseOrders.xaml`](Rules/C_R10_CreatePurchaseOrders.xaml) |
| **C-R11** | Filtrarea comenzilor externe (`run_id` null sau diferit de `run_id` curent) | [`Rules/C_R11_FilterExternalOrders.xaml`](Rules/C_R11_FilterExternalOrders.xaml) |
| **C-R12** | Eșec definitiv `POST /purchase-orders` (500 la toate cele 3 încercări → `PO_CREATION_FAILED`) | [`Rules/C_R12_HandlePoCreationFailure.xaml`](Rules/C_R12_HandlePoCreationFailure.xaml) |
| **C-R13** | Înregistrarea deciziilor (`POST /replenishment-decisions`, cheie `{sku}:decision`) | [`Rules/C_R13_RecordDecisions.xaml`](Rules/C_R13_RecordDecisions.xaml) |
| **C-R14** | Trimiterea notificărilor (`po_created`, `replenishment_review`, `stockout_risk`) | [`Rules/C_R14_SendNotifications.xaml`](Rules/C_R14_SendNotifications.xaml) |
| **C-R15** | *(CR-2)* Limită de valoare pe comanda de achiziție (`max_order_value_ron` → `ORDER_VALUE_REVIEW`) | [`Rules/C_R15_OrderValueLimit.xaml`](Rules/C_R15_OrderValueLimit.xaml) |

### Workflow-uri suport
- [`Main.xaml`](Main.xaml) — punctul de intrare (`in_BaseUrl`), citește `/context` și `/config`, sortează articolele în ordinea canonică, orchestrează evaluarea în memorie (`C-R01`..`C-R09`), scrierile (`C-R10`/`C-R12`, `C-R13`, `C-R14`) și raportul final (`POST /report`, cheie `report`).
- [`HubRequest.xaml`](HubRequest.xaml) — toate apelurile HTTP trec prin el, cu politica completă de reîncercare (3 încercări pe `5xx`/timeout/rețea, până la 10 așteptări `429` fără consum de încercare, oprire imediată la `429 RUN_REQUEST_LIMIT` și `503 RUN_PAUSED`, timeout 10 s, plus argumentul opțional `out_AllAttempts500` pentru verificarea strictă a condiției „500 la toate cele 3 încercări” din `C-R12` și `C-R14`).
- [`Helpers/FetchHubData.xaml`](Helpers/FetchHubData.xaml) — încarcă `/items`, `/stock`, `/demand`, `/suppliers`, `/cost-centers`, `/fx-rates` (cu selecția cursului EUR din data de lucru sau cea mai recentă zi bancară anterioară) și `/purchase-orders`.

## Inventar `Invoke Code` și coded workflows

- **0 activități `Invoke Code`** (0 linii).
- **0 coded workflows** (0 linii).
- Toată logica este implementată exclusiv cu activități XAML native Cross-platform.

## Ipoteze și decizii de proiectare

1. **Aritmetică exactă**: toate sumele, prețurile, cursurile, cererile și `on_time_rate` sunt parsate ca `Decimal` cu `CultureInfo.InvariantCulture` (niciodată `CDec(String)` sau `Double`). Rotunjirea `total_cost_ron` se face o singură dată la final cu `Math.Round(..., 2, MidpointRounding.AwayFromZero)`. `C-R08` compară exact, fără rotunjire.
2. **Data de lucru și cursul EUR în weekend**: data de lucru provine exclusiv din `GET /context` (`business_date`). Cursul EUR alege înregistrarea cu cea mai mare dată `<= business_date`, funcționând identic și pentru date de lucru în weekend.
3. **Ordine canonică vs ordine raport**: evaluarea în memorie rulează în ordinea canonică (`criticality` A, B, C, apoi `sku` crescător `StringComparer.Ordinal`) cu `spent` inițializat la `0` per centru de cost; `POST /report` păstrează exact ordinea din `GET /items`.
4. **Precedența `C-R08` și `C-R09`**: după alegerea ofertei (`C-R07`), se evaluează ambele reguli; dacă ambele eșuează, decizia conține ambele coduri (`["PRICE_INCREASE_REVIEW","BUDGET_EXCEEDED"]`) și nu consumă buget. `C-R12` nu restituie bugetul și nu modifică alte articole.
5. **Repornire și idempotență**: la repornire, robotul nu depinde de stare locală, exclude comenzile cu `run_id` curent (`C-R11`) și recalculează determinist toate deciziile cu `spent = 0`, retrimitând scrierile cu aceleași chei de idempotență și aceleași corpuri (hub-ul răspunde cu replay și întoarce aceeași `po_number`, fără duplicate și fără `422 IDEMPOTENCY_KEY_REUSED`).
6. **Eșecuri definitive (`C-R12` și notificări)**: `PO_CREATION_FAILED` și omiterea unei notificări se aplică strict când `HubRequest.xaml` raportează `out_Failed = True` și `out_AllAttempts500 = True` (HTTP 500 la toate cele 3 încercări). Dacă a apărut un `503` sau timeout printre încercări (sau un `422`), robotul se oprește cu excepție (cod de ieșire nenul).
7. **Cererea de modificare CR-2 (`C-R15`, `ORDER_VALUE_REVIEW`)**: activată dinamic doar când `max_order_value_ron` este prezent și nenul în `GET /config` (altfel fără limită, păstrând comportamentul de bază fără regresii). Regula însumează `total_cost_ron` (deja rotunjite) ale articolelor `ORDER_CREATED` per furnizor după alocarea bugetului și înainte de `POST /purchase-orders`: comenzile strict peste limită nu se trimit, articolele lor trec în `MANUAL_REVIEW` cu codul unic `ORDER_VALUE_REVIEW` (păstrând oferta și `po_number: null`), banii rămân în `spent`, furnizorul nu primește `po_created`, iar notificările de revizuire/risc se trimit normal.
