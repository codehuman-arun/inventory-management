# Architecture Diagram

```mermaid
graph TB
    subgraph Browser["Browser (Port 3000)"]
        subgraph VueApp["Vue 3 Application"]
            Router["Vue Router\n/ /inventory /orders\n/demand /spending /reports"]

            subgraph Views["Views (client/src/views/)"]
                Dashboard["Dashboard.vue"]
                Inventory["Inventory.vue"]
                Orders["Orders.vue"]
                Demand["Demand.vue"]
                Spending["Spending.vue"]
                Reports["Reports.vue"]
            end

            subgraph Components["Components (client/src/components/)"]
                FilterBar["FilterBar.vue\n(Global Filters)"]
                Modals["Detail Modals\n(Inventory/Order/Product\nBacklog/Cost)"]
                ProfileMenu["ProfileMenu.vue\nTasksModal.vue"]
                LangSwitcher["LanguageSwitcher.vue"]
            end

            subgraph Composables["Composables (client/src/composables/)"]
                useFilters["useFilters.js\nselectedPeriod/Location\nCategory/Status"]
                useAuth["useAuth.js\ncurrentUser, tasks"]
                useI18n["useI18n.js\nlocale, t(), currency"]
            end

            subgraph Locales["Locales"]
                EN["en.js"]
                JA["ja.js"]
            end

            APIClient["api.js\n(Axios HTTP Client)\nbaseURL: localhost:8001/api"]
            CurrencyUtil["utils/currency.js\nUSD / JPY formatting"]
        end
    end

    subgraph FastAPI["FastAPI Backend (Port 8001)"]
        subgraph Endpoints["API Endpoints (server/main.py)"]
            InventoryAPI["/api/inventory\n/api/inventory/{id}"]
            OrdersAPI["/api/orders\n/api/orders/{id}"]
            DashboardAPI["/api/dashboard/summary"]
            DemandAPI["/api/demand"]
            BacklogAPI["/api/backlog"]
            SpendingAPI["/api/spending/*\nsummary/monthly/categories\ntransactions"]
            ReportsAPI["/api/reports/*\nquarterly/monthly-trends"]
            TasksAPI["/api/tasks\nPOST/DELETE/PATCH"]
            POAPI["/api/purchase-orders"]
        end

        subgraph Filtering["Filter Logic"]
            ApplyFilters["apply_filters()\nwarehouse, category, status"]
            FilterMonth["filter_by_month()\nmonth / quarter"]
        end

        subgraph Models["Pydantic Models"]
            InventoryModel["InventoryItem"]
            OrderModel["Order"]
            DemandModel["DemandForecast"]
            BacklogModel["BacklogItem"]
            POModel["PurchaseOrder"]
        end

        MockData["mock_data.py\n(In-Memory Data Store)"]
    end

    subgraph DataFiles["JSON Data Files (server/data/)"]
        inventory_json["inventory.json"]
        orders_json["orders.json (148KB)"]
        demand_json["demand_forecasts.json"]
        backlog_json["backlog_items.json"]
        spending_json["spending.json"]
        transactions_json["transactions.json"]
        po_json["purchase_orders.json"]
    end

    subgraph Tests["Tests (tests/backend/)"]
        TestClient["pytest + FastAPI TestClient"]
        TestFiles["test_inventory.py\ntest_dashboard.py\ntest_misc_endpoints.py"]
    end

    %% Frontend data flow
    Router --> Views
    Views --> FilterBar
    Views --> Modals
    Views --> useFilters
    Views --> APIClient
    useFilters --> FilterBar
    useI18n --> EN & JA
    useI18n --> CurrencyUtil

    %% API calls
    APIClient -->|"GET ?warehouse=X&category=Y\n&status=Z&month=M"| Endpoints

    %% Backend internal flow
    Endpoints --> Filtering
    Filtering --> MockData
    MockData --> Models
    Models -->|JSON Response| APIClient

    %% Data loading at startup
    DataFiles -->|"load_json_file()"| MockData

    %% Tests
    TestClient --> Endpoints
```

## Key Architectural Notes

- **Filter System**: `useFilters.js` composable holds global state; all 4 filters flow as query params to every API call
- **I18n**: EN/JP support baked into composables with localStorage persistence and USD/JPY conversion
- **No Database**: All data loaded from 7 JSON files into memory at startup via `mock_data.py`
- **Validation**: Every API response passes through Pydantic models before returning to client
- **State Pattern**: Raw data in `ref()`, derived data in `computed()` — no Vuex/Pinia needed
