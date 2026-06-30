# camel_lms_db schema

## progress
- customer_id TEXT PRIMARY KEY
- b1 INTEGER
- b2 INTEGER
- b3 INTEGER
- exam INTEGER

## exams
- id INTEGER PRIMARY KEY
- customer_id TEXT
- answers TEXT
- submitted_at TEXT

## lms_results
- email TEXT PRIMARY KEY
- score INTEGER
- passed INTEGER
- completed_at TEXT
