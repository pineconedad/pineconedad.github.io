---
title: Text2SQL Analytics
year: 2025
code: "https://github.com/pineconedad/text2sql-analytics"
image: "/assets/images/other_projects/text2sql-schema.png"
image_alt: "Entity-relationship diagram of the PostgreSQL database queried by Text2SQL Analytics"
---

A FastAPI service that turns natural-language questions into read-only PostgreSQL queries through Gemini. A statement-level guard rejects writes and schema changes before they reach the database, with row limits and timeouts, all covered by pytest.
