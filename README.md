# ExportPilot

**Export compliance and incentive assistant for Indian exporters**

ExportPilot helps MSMEs, customs house agents, and export teams check whether a shipment is compliant and estimate applicable export incentives before customs clearance.

Built for the Logithon hackathon, ExportPilot is guided by a simple principle:

> **Rules decide. The LLM extracts and explains.**

The LLM does not decide eligibility, calculate incentive amounts, or choose statutory rates. Those decisions come from deterministic rules and verified source data.

## What ExportPilot Will Do

- Create a shipment-specific document checklist
- Extract fields from commercial invoices, packing lists, shipping bills, and purchase orders
- Compare values, quantities, HS codes, weights, consignments, and Incoterms across documents
- Flag compliance gaps and mismatches with severity and suggested fixes
- Estimate RoDTEP, RoSCTL, and Duty Drawback eligibility
- Show the formula, rate, cap, notification reference, and validity period behind each result
- Answer questions with grounded explanations and citations
- Export a traceable PDF report

## Supported Scope

The product specification prioritizes:

- **Textiles and apparel:** HS chapters 50–63
- **Engineering goods:** HS chapters 72, 73, 84, and 85
- **Generic fallback:** Other 8-digit ITC-HS codes, clearly marked with limited coverage

Planned document inputs include digital PDFs, manual shipment entry, and best-effort OCR or vision extraction for scans.

## How It Works

```text
Shipment + Documents
        |
        v
PDF text extraction / manual entry
        |
        v
Normalized shipment data
        |
        v
Deterministic rules engine
        |
        +--> Checklists
        +--> Mismatch findings
        +--> Compliance findings
        +--> Incentive calculations
        |
        v
Grounded explanation with citations
```

Every rule and verified rate is intended to include its source document, page, effective date range, verifier, verification date, and notification reference.

## Planned Technology

| Area | Technology |
|---|---|
| Language | Python 3.11+ |
| API | FastAPI and Pydantic v2 |
| PDF extraction | PyMuPDF; optional OCR and table extraction |
| Rules engine | Deterministic Python rules |
| Incentive data | Hand-reviewed CSV data and provenance |
| Search | PostgreSQL with pgvector and full-text search |
| LLM | Provider adapter supporting Gemini or Groq |
| Deployment | Docker and Docker Compose |
| Tests | pytest and Ruff |

## Repository Status

The repository currently contains the project specification and implementation plan. The planned application and test suites are not yet present in this repository state.

| File | Purpose |
|---|---|
| [`SPEC.md`](SPEC.md) | Product scope, user flows, API contract, rules, and acceptance criteria |
| [`PLAN.md`](PLAN.md) | Two-day implementation plan and build status |
| [`CLAUDE.md`](CLAUDE.md) | Engineering constraints and repository conventions |
| [`pyproject.toml`](pyproject.toml) | Python version, dependencies, pytest, and Ruff configuration |
| [`Dockerfile`](Dockerfile) | Intended API container build |
| [`docker-compose.yml`](docker-compose.yml) | Intended API and PostgreSQL with pgvector services |
| [`.env.example`](.env.example) | Supported environment variables |

## Intended Project Layout

```text
backend/app/
  api/            FastAPI routes
  models/         Shared Pydantic models
  extraction/     PDF and document extraction
  normalise/      Shipment field normalization
  rules/          Compliance, mismatch, eligibility, and amount rules
  rates/          Verified incentive-rate repositories
  retrieval/      Corpus retrieval
  explain/        Grounded answer generation
frontend/         Shipment and report interface
data/corpus/      Read-only source documents
data/rates/       Verified hand-reviewed rate data
data/testset/     Shipment fixtures and golden tests
tests/            Unit, API, and golden tests
```

## Environment Configuration

Create a local environment file from the example:

```bash
cp .env.example .env
```

Available settings include:

```dotenv
LLM_PROVIDER=fake
GEMINI_API_KEY=
GROQ_API_KEY=
DATABASE_URL=postgresql://exportpilot:exportpilot@localhost:5432/exportpilot
EXPORTPILOT_DATA_DIR=
GEMINI_MODEL=gemini-flash-latest
GROQ_MODEL=openai/gpt-oss-120b
```

Use `LLM_PROVIDER=fake` for offline tests and demonstrations that do not require a live provider.

## Development Commands

Once the application source is present, the repository documents these root commands:

```bash
# Run the test suite
pytest -q

# Start the API
uvicorn app.main:app --reload --app-dir backend

# Start PostgreSQL with pgvector
docker compose up -d db

# Run repository quality and evaluation commands
make test
make eval
make eval-retrieval
```

The API will normally be available at `http://localhost:8000/docs` and the UI at `http://localhost:3000`.

## Demo Flow

1. Enter a shipment: item, HS code, destination, transport mode, and FOB value.
2. Upload or enter the invoice, packing list, shipping bill, and purchase order.
3. Review mismatches and compliance blockers.
4. Inspect the incentive estimate and its source citations.
5. Ask why a scheme applies or does not apply.
6. Export the report.

## Safety and Accuracy

- Rates and exemptions must come only from verified corpus data.
- Missing or out-of-date rates must return “validity must be confirmed,” rather than a guess.
- Money calculations use decimal values, never floating-point amounts.
- Every generated explanation must stay within the engine's findings and retrieved evidence.
- Source data under `data/corpus/` is treated as read-only.

## Contributing

Before changing implementation or rules:

1. Read [`SPEC.md`](SPEC.md) for product scope.
2. Read [`CLAUDE.md`](CLAUDE.md) for mandatory engineering constraints.
3. Use [`PLAN.md`](PLAN.md) to identify the relevant workstream.
4. Add unit or golden tests for every rule and date boundary.
5. Preserve source, page, notification, and verification metadata.

## License

No license has been added to this repository yet.
