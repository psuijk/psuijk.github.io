---
heading: Client Work at RTS Labs
intro: Production systems for enterprise clients in logistics, manufacturing, and private equity. I built each system as the sole developer unless noted. Industries appear by name; client identities remain confidential.
---

## Field-service scheduling and routing platform

Problem: A large field-service operation needed to coordinate technician schedules and routes using data from several internal systems.

Solution: I contribute to an established production platform with a Go backend and a service architecture integrating external data sources.

*Stack: Go, Azure, Snowflake, React.*

## Invoice processing for a major logistics company

Problem: Contractors submitted invoices in varied formats, requiring manual entry into the client's internal system.

Solution: I built an AWS Lambda pipeline to extract relevant fields, normalize the data, and send the result to an internal API. The automation reduced manual processing effort by 87%.

*Stack: Python, AWS Lambda, S3, Claude.*

## Natural-language-to-SQL system for a manufacturing client

Problem: A manufacturing client had a large archive of PDFs and legacy Excel files without structured digital query capability.

Solution: I built the backend for an ingestion pipeline and a natural-language-to-SQL agent. The ingestion pipeline processed more than 4,000 PDFs and legacy Excel files, extracted structured records, and populated a Microsoft SQL Server database. The agent lets client staff query historical data in plain English. Each query follows an iterative process: generate SQL, evaluate the results, and revise the SQL when results are insufficient.

*Stack: Python, FastAPI, MS SQL Server, Azure, Gemini.*

## Financial data pipeline for a private equity firm

Problem: A private equity firm collected economic metrics from portfolio-company vendors, each with a different file format.

Solution: I built a pipeline to parse source files, extract key metrics, and output a consistent schema. The automation reduced manual processing time by 33%.

*Stack: Python, Azure Functions, Claude, Gemini.*
