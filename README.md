# FHIR Microservice — .NET / C# + GraphQL

A production-style microservice demonstrating FHIR R4 integration with GraphQL,
built with .NET 8 and C#. Based on real-world patterns used in clinical EMR platforms.

## Features

- FHIR R4 compliant REST endpoints (Patient, Observation, Encounter resources)
- GraphQL API layer for flexible clinical data querying
- SQL Server integration with optimized clinical data models
- NUnit test coverage for all service layers
- Docker Compose setup for local development
- HIPAA-aligned data handling patterns

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | C# / .NET 8 |
| API | GraphQL (Hot Chocolate) + REST |
| Clinical Standard | HL7 FHIR R4 |
| Database | SQL Server |
| Testing | NUnit, Postman collections |
| DevOps | Docker Compose |

## Project Structure

\`\`\`
fhir-microservice-dotnet/
├── src/
│   ├── FhirService.Api/          # GraphQL + REST endpoints
│   ├── FhirService.Core/         # Domain models & FHIR mappings
│   ├── FhirService.Data/         # SQL Server repositories
│   └── FhirService.Tests/        # NUnit test suite
├── docker-compose.yml
└── README.md
\`\`\`

## Getting Started

\`\`\`bash
git clone https://github.com/Kerwin-Core/fhir-microservice-dotnet
cd fhir-microservice-dotnet
docker-compose up
\`\`\`

## FHIR Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /fhir/Patient/{id} | Retrieve patient resource |
| POST | /fhir/Patient | Create patient resource |
| GET | /fhir/Observation | Query clinical observations |
| POST | /graphql | GraphQL query interface |

## Author

Kerwin Arias — Senior Software Developer · Healthtech  
[LinkedIn](https://www.linkedin.com/in/kerwin-alexander-arias-36b8a3170)
